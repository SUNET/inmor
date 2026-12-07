Docker Compose Deployment
=========================

This guide covers deploying Inmor using Docker Compose for production environments.
For an existing deployment, follow :doc:`upgrades/0.6.1` before starting the
new images.

.. danger::

   Existing deployments must run ``pg_upgrade`` on every PostgreSQL 14 or 15
   data volume **before** starting this version's PostgreSQL 18 container.
   Follow :doc:`postgresql-upgrade`; starting PostgreSQL 18 against an
   unconverted volume will fail.

.. danger::

   **Security Critical: Protect the Admin API**

   The Admin API (port 8000) provides full management access to the Trust Anchor,
   including the ability to:

   * Create and revoke trust marks
   * Add and remove subordinate entities
   * Modify the Trust Anchor's entity configuration

   **In production, direct Admin API callers MUST use API keys.** Always use
   HTTPS and consider additional controls at the reverse proxy, such as:

   * IP allowlisting (restrict to management network)
   * VPN-only access
   * Client certificate authentication (mTLS)
   * OAuth2/OIDC authentication

   **Never expose the Admin API directly to the internet without authentication.**

   See :doc:`reverse-proxy` for configuration examples.

Admin API command examples in this guide assume ``INMOR_API_KEY`` contains a
key created as described in :doc:`guides/api-keys`::

   export INMOR_API_KEY="YOUR_KEY_HERE"

Architecture
------------

The Docker Compose setup includes 5 services:

* **ta** - Trust Anchor (Rust) on port 8080
* **admin** - Admin Portal (Django) on port 8000
* **db** - PostgreSQL 18 database
* **redis** - Redis 7 for caching and federation data
* **frontend** - UI for admin work on port 5173

.. code-block:: yaml

   services:
     ta:
       image: docker.sunet.se/inmor:0.6.1
       ports:
         - "8080:8080"
       depends_on:
         redis:
           condition: service_healthy

     admin:
       image: docker.sunet.se/inmor-admin:0.6.1
       ports:
         - "8000:8000"
       depends_on:
         db:
           condition: service_healthy
         redis:
           condition: service_healthy
         ta:
           condition: service_healthy

     db:
       image: postgres:18-alpine
       ports:
         - "5432:5432"
     redis:
       image: redis:7-alpine

     frontend:
       image: docker.sunet.se/inmor-frontend:0.6.1
       depends_on:
         - admin
       ports:
         - "127.0.0.1:5173:80"

Production Deployment
---------------------

For production, you typically deploy behind a reverse proxy (nginx, Apache, Traefik)
that handles TLS termination. The internal services communicate over HTTP.

In this example, the TA is running as https://realta.labb.sunet.se , we have separate subdomain
for TA admin frontend and API service.

1. Create production configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Create a ``docker-compose.prod.yml`` override::

   services:
     ta:
       ports:
         - "127.0.0.1:8080:8080"  # Only bind to localhost
       environment:
         - RUST_LOG=info
     healthcheck:
       test: ['CMD', 'curl', '--fail', '--silent', 'http://localhost:8080/health']
       interval: 5s
       timeout: 5s
       retries: 5
       start_period: 10s
     volumes:
       - ./taconfig.toml:/app/taconfig.toml
       - ./private.json:/app/private.json
       - ./publickeys:/app/publickeys
       - ./historical_keys:/app/historical_keys
       - ./templates:/app/templates

     admin:
       ports:
         - "127.0.0.1:8000:8000"  # Only bind to localhost
       command: /app/docker-entrypoint.sh
       environment:
         - INSIDE_CONTAINER=true
         - CORS_ORIGINS=https://taui.labb.sunet.se,https://taapi.labb.sunet.se,http://localhost:5173
         - CSRF_TRUSTED_ORIGINS=https://taui.labb.sunet.se,https://taapi.labb.sunet.se
         - LOGIN_REDIRECT_URL=https://taui.labb.sunet.se/
       volumes:
         - ./localsettings.py:/app/inmoradmin/localsettings.py
         - ./private.json:/app/private.json
         - ./publickeys:/app/publickey
         - ./historical_keys:/app/historical_keys

     db:
       ports: []  # Don't expose to host
       environment:
         - POSTGRES_PASSWORD=your_secure_password

2. Create production settings
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Create ``localsettings.py`` for Django::

   # Production settings override
   DEBUG = False
   ALLOWED_HOSTS = ['your-domain.example.com', 'localhost', '127.0.0.1', 'admin', 'taapi.labb.sunet.se', 'taui.labb.sunet.se']
   SECRET_KEY = 'your-production-secret-key'

   # Use your production domain
   TA_DOMAIN = 'https://realta.labb.sunet.se'
   # Add the required endpoints for TA
   FEDERATION_ENTITY = {
    "federation_fetch_endpoint": f"{TA_DOMAIN}/fetch",
    "federation_list_endpoint": f"{TA_DOMAIN}/list",
    "federation_resolve_endpoint": f"{TA_DOMAIN}/resolve",
    "federation_trust_mark_status_endpoint": f"{TA_DOMAIN}/trust_mark_status",
    "federation_trust_mark_list_endpoint": f"{TA_DOMAIN}/trust_mark_list",
    "federation_trust_mark_endpoint": f"{TA_DOMAIN}/trust_mark",
    "federation_historical_keys_endpoint": f"{TA_DOMAIN}/historical_keys",
    "federation_collection_endpoint": f"{TA_DOMAIN}/collection",
   }
   TRUSTMARK_PROVIDER = 'https://federation.your-domain.example.com'

   # Reverse proxy settings (REQUIRED — see section below)
   SECURE_SSL_REDIRECT = False
   SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')

   # Trust marks issued to the TA itself
   TA_TRUSTMARKS = [
       {
           "trust_mark_type": "https://your-domain.example.com/trustmark/member",
           "mark": "eyJ...<JWT>..."  # Pre-issued trust mark JWT
       }
   ]

   # Trusted trust mark issuers
   TA_TRUSTED_TRUSTMARK_ISSUERS = {
       "https://other-ta.example.com/trustmark/verified": [
           "https://other-ta.example.com"
       ]
   }

3. Create production taconfig.toml
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Update ``taconfig.toml`` for production::

   domain = "https://federation.your-domain.example.com"
   redis_uri = "redis://redis:6379"

   # TLS is handled by reverse proxy, so these can be self-signed or omitted
   # tls_cert = "cert.pem"
   # tls_key = "key.pem"

   # SSRF protection: do NOT set allow_http in production.
   # When omitted (or false), all outbound federation requests enforce HTTPS
   # and reject targets that resolve to private/loopback IP ranges.
   # allow_http = false

4. Deploy with production compose
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

::

   docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d

Running Behind a Reverse Proxy
------------------------------

In production, a reverse proxy (nginx, Caddy, Apache) terminates TLS and
forwards plain HTTP to the Django admin service. Without the correct Django
settings, this causes **301 redirects on POST requests** — Django's
``SecurityMiddleware`` sees an ``http://`` request and redirects to ``https://``,
which drops the POST body.

Two settings in ``localsettings.py`` are **required**::

   # Do NOT let Django redirect to HTTPS — the reverse proxy handles that.
   SECURE_SSL_REDIRECT = False

   # Trust the X-Forwarded-Proto header set by the reverse proxy so Django
   # knows the original request was HTTPS (needed for CSRF, secure cookies, etc.)
   SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')

The reverse proxy must set the ``X-Forwarded-Proto`` header. Example for nginx:

.. code-block:: nginx

   location / {
       proxy_pass http://127.0.0.1:8000;
       proxy_set_header Host $host;
       proxy_set_header X-Real-IP $remote_addr;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       proxy_set_header X-Forwarded-Proto $scheme;
   }

See :doc:`reverse-proxy` for complete nginx, Apache, and Caddy configurations.

Volume Mounts
-------------

The following volumes should be mounted for production:

Trust Anchor (ta)
^^^^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Volume
     - Description
   * - ``./taconfig.toml:/app/taconfig.toml``
     - TA configuration file
   * - ``./private.json:/app/private.json``
     - Primary signing key
   * - ``./publickeys:/app/publickeys``
     - Public keys directory
   * - ``./historical_keys:/app/historical_keys``
     - Historical/expired keys

Admin Portal (admin)
^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Volume
     - Description
   * - ``./admin/private.json:/app/private.json``
     - Admin signing key
   * - ``./publickeys:/app/publickeys``
     - Public keys directory
   * - ``./historical_keys:/app/historical_keys``
     - Historical keys for JWT generation
   * - ``./localsettings.py:/app/inmoradmin/localsettings.py``
     - Production settings override

Database Persistence
--------------------

The PostgreSQL database stores:

* Subordinate entities and their statements
* Trust mark types and issued trust marks
* Entity metadata and configurations

Mount a persistent volume::

   services:
     db:
       volumes:
         - postgres_data:/var/lib/postgresql

   volumes:
     postgres_data:

When moving an existing deployment from PostgreSQL 14 or 15 to 18, a persistent
volume must be converted before the new database service starts. See
:doc:`postgresql-upgrade` for the required backup, ``pg_upgrade``, verification,
and rollback procedure.

Database Backup
^^^^^^^^^^^^^^^

Backup the database regularly::

   docker compose exec db pg_dump -U postgres postgres > backup.sql

Restore from backup::

   docker compose exec -T db psql -U postgres postgres < backup.sql

Redis Data
----------

Redis stores the federation runtime data:

* Entity configurations (``inmor:entity_id``)
* Subordinate statements (``inmor:subordinates``)
* Trust marks by entity (``inmor:tm:{domain}``)
* Trust mark type memberships (``inmor:tmtype:{type}``)
* Entity type sets (``inmor:rp``, ``inmor:op``, ``inmor:taia``)
* Collection data (``inmor:collection:*``) — populated by ``inmor-collection``

Preserve Redis backups across the 0.6.0 upgrade. Older trust mark digests
that exist only in Redis cannot be recovered from PostgreSQL. After restoring
Redis, the following commands refresh individual indexes::

   # Rebuild entity configuration
   curl -X POST -H "X-API-Key: $INMOR_API_KEY" \
     http://localhost:8000/api/v1/server/entity

   # Rebuild historical keys
   curl -X POST -H "X-API-Key: $INMOR_API_KEY" \
     http://localhost:8000/api/v1/server/historical_keys

   # Restore the all-time trust mark digest index
   docker compose exec admin python manage.py reload_issued_tms

   # Deliver committed subordinate and trust mark changes still awaiting publication
   docker compose exec admin python manage.py retry_publications

   # Rebuild collection data (walks the federation tree)
   docker compose exec ta ./inmor-collection -c taconfig.toml https://ta.example.com

.. _collection-cli:

Entity Collection CLI (``inmor-collection``)
--------------------------------------------

The ``inmor-collection`` binary walks a federation tree starting from a trust anchor,
discovers all subordinate entities, and stores their collection data in Redis.
The ``/collection`` endpoint on the Trust Anchor reads this data.

**Usage:**

.. code-block:: bash

   inmor-collection -c <config-file> <trust-anchor-entity-id>

**Arguments:**

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Argument
     - Description
   * - ``-c, --config <FILE>``
     - Path to ``taconfig.toml`` (used for Redis URI)
   * - ``<trust_anchor>``
     - Entity ID of the trust anchor to walk (e.g., ``https://ta.example.com``)

**Example:**

.. code-block:: bash

   # Run inside the Docker container
   docker compose exec ta ./inmor-collection -c taconfig.toml https://ta.example.com

   # With debug logging
   docker compose exec ta sh -c 'RUST_LOG=debug ./inmor-collection -c taconfig.toml https://ta.example.com'

**How it works:**

1. Connects to Redis using the URI from ``taconfig.toml``
2. Fetches the trust anchor's entity configuration and extracts its trust mark
   recognition maps (``trust_mark_issuers`` / ``trust_mark_owners``)
3. Recursively discovers all subordinates by following ``federation_list_endpoint`` links
4. For each entity, extracts entity types, Entity Type Info (see
   :ref:`Entity Type Info extraction <collection-entity-info>`), and trust marks
5. Verifies each entity's trust marks against the trust anchor and indexes the
   verified ones by trust mark type, so the ``/collection`` ``trust_mark_type``
   filter matches only verified marks
6. Writes all data to **staging Redis keys** (``inmor:collection:staging:*``) during the walk
7. On completion, atomically swaps staging keys to live keys using a Redis RENAME
   pipeline wrapped in ``MULTI``/``EXEC``

The staging-to-live swap ensures the ``/collection`` endpoint never serves partial data
during a walk.

If a write to the trust mark index (``by_trustmark:*``, ``trustmark_types``) or
the Intermediate index (``intermediates``) fails during the walk, the walk logs
the failure and exits with an error **without** swapping, so the previous
collection, its counts and ``last_updated`` stay live until the next
successful walk.

.. _collection-entity-info:

**Entity Type Info extraction:**

For each known entity type in the entity's metadata, the walker copies these
informational claims (OpenID Federation sec 5.2.2), including every
language-tagged variant such as ``display_name#sv``: ``display_name``,
``description``, ``keywords``, ``contacts``, ``logo_uri``, ``policy_uri``,
``information_uri``, ``organization_name`` and ``organization_uri``. Other
metadata (keys, endpoints, ...) is never copied.

When ``display_name`` is not set, it is filled per language tag from the
first available of the following (Entity Collection spec sec 5.2). Language
tags are compared case-insensitively, so ``client_name#sv-se`` does not add a
second Swedish name next to ``display_name#sv-SE``:

1. ``client_name`` for ``openid_relying_party`` and ``oauth_client``, or
   ``resource_name`` for ``oauth_resource``
2. ``organization_name`` (all entity types)

Trust chains are **not** validated during the walk: an entity is listed when
its own entity configuration verifies. The collection is informational and
clients must still resolve and validate the entity.

**Redis keys populated:**

.. list-table::
   :header-rows: 1
   :widths: 40 15 45

   * - Key
     - Type
     - Content
   * - ``inmor:collection:entities``
     - Hash
     - entity_id → JSON entity object
   * - ``inmor:collection:by_type:{type}``
     - Set
     - entity_ids of that type
   * - ``inmor:collection:by_trustmark:{type}``
     - Set
     - entity_ids with a verified trust mark of that type
   * - ``inmor:collection:trustmark_types``
     - Set
     - registry of indexed trust mark types (enumerates the ``by_trustmark`` keys)
   * - ``inmor:collection:trust_anchor``
     - String
     - Entity Identifier the collection was walked from
   * - ``inmor:collection:all_sorted``
     - ZSet
     - entity_ids for ordering
   * - ``inmor:collection:intermediates``
     - Set
     - entity_ids below the trust anchor whose ``federation_list_endpoint`` is a string
   * - ``inmor:collection:last_updated``
     - String
     - Unix timestamp of last walk

**Scheduling:**

The tool is designed to run periodically via cron or systemd-timer.
See :ref:`scheduled-tasks` for cron and systemd timer configuration examples.

.. _scheduled-tasks:

Scheduled Tasks
---------------

Inmor requires three periodic tasks for production operation:

1. **Entity configuration regeneration** — keeps the TA's entity statement up to date
   (e.g. after adding subordinates, trust marks, or changing metadata via the Admin portal)
2. **Subordinate renewal** — re-fetches and re-verifies all active subordinate entity
   configurations, regenerates signed statements, and updates the database and Redis
3. **Collection walk** — discovers all entities in the federation tree and populates
   the ``/collection`` endpoint

.. _regenerate-entity:

Entity Configuration Regeneration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The ``regenerate_entity`` management command regenerates the Trust Anchor's entity
configuration JWT and stores it in Redis. Run this periodically so that changes made
via the Admin portal (new subordinates, trust marks, metadata) are reflected in the
entity statement served at ``/.well-known/openid-federation``.

**Manual run:**

.. code-block:: bash

   # Via just
   just regenerate-entity

   # Or directly
   docker compose exec admin python manage.py regenerate_entity

**Cron (recommended for production):**

.. code-block:: bash

   # Run every minute
   * * * * * cd /path/to/inmor && /usr/bin/docker compose exec -T admin python manage.py regenerate_entity >> /tmp/inmor-regenerate.log 2>&1

**Systemd timer (alternative):**

Create ``~/.config/systemd/user/inmor-regenerate-entity.service``:

.. code-block:: ini

   [Unit]
   Description=Regenerate inmor Trust Anchor entity configuration

   [Service]
   Type=oneshot
   WorkingDirectory=/path/to/inmor
   ExecStart=/usr/bin/docker compose exec -T admin python manage.py regenerate_entity

Create ``~/.config/systemd/user/inmor-regenerate-entity.timer``:

.. code-block:: ini

   [Unit]
   Description=Regenerate inmor entity configuration every minute

   [Timer]
   OnCalendar=*-*-* *:*:00
   Persistent=true

   [Install]
   WantedBy=timers.target

Enable the timer::

   systemctl --user daemon-reload
   systemctl --user enable --now inmor-regenerate-entity.timer

   # Ensure timers survive logout/reboot
   loginctl enable-linger $(whoami)

.. _renew-subordinates:

Subordinate Renewal
^^^^^^^^^^^^^^^^^^^

The ``renew_subordinates`` management command renews all active subordinates by
re-fetching and verifying their entity configurations, regenerating signed
subordinate statements, and updating both the database and Redis. Each
subordinate is processed independently — a failure on one does not stop the
others.

**Manual run:**

.. code-block:: bash

   docker compose exec admin python manage.py renew_subordinates

**Cron (recommended for production):**

.. code-block:: bash

   # Run every 5 minutes
   */5 * * * * cd /path/to/inmor && /usr/bin/docker compose exec -T admin python manage.py renew_subordinates >> /tmp/inmor-renew-subordinates.log 2>&1

**Systemd timer (alternative):**

Create ``~/.config/systemd/user/inmor-renew-subordinates.service``:

.. code-block:: ini

   [Unit]
   Description=Renew all active inmor subordinates

   [Service]
   Type=oneshot
   WorkingDirectory=/path/to/inmor
   ExecStart=/usr/bin/docker compose exec -T admin python manage.py renew_subordinates

Create ``~/.config/systemd/user/inmor-renew-subordinates.timer``:

.. code-block:: ini

   [Unit]
   Description=Renew inmor subordinates every 5 minutes

   [Timer]
   OnCalendar=*-*-* *:*:00/5
   Persistent=true

   [Install]
   WantedBy=timers.target

Enable::

   systemctl --user daemon-reload
   systemctl --user enable --now inmor-renew-subordinates.timer

Collection Walk Scheduling
^^^^^^^^^^^^^^^^^^^^^^^^^^

See :ref:`collection-cli` above for details on ``inmor-collection``.

**Cron:**

.. code-block:: bash

   # Run every 5 minutes
   */5 * * * * cd /path/to/inmor && /usr/bin/docker compose exec -T ta ./inmor-collection -c taconfig.toml https://ta.example.com >> /tmp/inmor-collection.log 2>&1

**Systemd timer:**

Create ``~/.config/systemd/user/inmor-collection.service``:

.. code-block:: ini

   [Unit]
   Description=Walk federation tree and populate collection data

   [Service]
   Type=oneshot
   WorkingDirectory=/path/to/inmor
   ExecStart=/usr/bin/docker compose exec -T ta ./inmor-collection -c taconfig.toml https://ta.example.com

Create ``~/.config/systemd/user/inmor-collection.timer``:

.. code-block:: ini

   [Unit]
   Description=Run inmor collection walk every 5 minutes

   [Timer]
   OnCalendar=*-*-* *:*:00/5
   Persistent=true

   [Install]
   WantedBy=timers.target

Enable::

   systemctl --user daemon-reload
   systemctl --user enable --now inmor-collection.timer

Health Checks
-------------

All services have health checks configured:

* **ta**: ``GET /health`` — verifies Redis connectivity, returns ``{"status": "ok"}`` (200) or ``{"status": "error", "detail": "redis unavailable"}`` (503)
* **admin**: Django application health
* **db**: PostgreSQL ready check (``pg_isready``)
* **redis**: Redis ping

The TA ``/health`` endpoint is used as the Docker healthcheck::

   healthcheck:
     test: ['CMD', 'curl', '--insecure', '--fail', '--silent', 'https://localhost:8080/health']
     interval: 5s
     timeout: 5s
     retries: 5
     start_period: 10s

For detailed operational status (subordinate counts, trust mark types, collection stats),
use the ``/status`` endpoint::

   curl https://your-ta-domain/status

Example response:

.. code-block:: json

   {
     "entity_id": "https://federation.example.com",
     "version": "0.3.0",
     "status": "ok",
     "keys": {
       "public_keys": 3,
       "historical_keys_available": true
     },
     "subordinates": {
       "direct": 4
     },
     "trust_marks": {
       "types": [
         "https://example.com/trustmark/member",
         "https://example.com/trustmark/certified"
       ],
       "total_issued": 89
     },
     "collection": {
       "total_entities": 523,
       "openid_providers": 150,
       "openid_relying_parties": 300,
       "intermediates": 10,
       "last_updated": 1708420000
     }
   }

Monitor health status::

   docker compose ps
   docker compose logs --tail=100

Scaling Considerations
----------------------

For high-availability deployments:

1. **Redis**: Use Redis Cluster or Redis Sentinel
2. **PostgreSQL**: Use PostgreSQL replication or managed service
3. **Trust Anchor**: Can be scaled horizontally behind a load balancer
4. **Admin Portal**: Can be scaled horizontally, ensure shared Redis/PostgreSQL

Environment Variables
---------------------

Trust Anchor (ta)
^^^^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Variable
     - Description
   * - ``RUST_LOG``
     - Log level (debug, info, warn, error)

Admin Portal (admin)
^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Variable
     - Description
   * - ``INSIDE_CONTAINER``
     - Set to ``true`` when running in Docker
   * - ``FEDERATION_FETCH_ALLOW_HTTP``
     - Allow Admin federation fetches to use HTTP and private addresses. Development only; defaults to ``false``.
   * - ``DB_HOST``
     - PostgreSQL host (default: ``db``)
   * - ``DB_PORT``
     - PostgreSQL port (default: ``5432``)
   * - ``REDIS_LOCATION``
     - Redis URL (default: ``redis://redis:6379/0``)
   * - ``HISTORICAL_KEYS_DIR``
     - Path to historical keys (default: ``./historical_keys``)

.. _generating-the-signing-key:

Generating the Signing Key
--------------------------

The Trust Anchor signs every entity statement and trust mark with the private
key in ``private.json`` and publishes the matching public keys from
``publickeys/``. The ``inmor-keygeneration`` binary, bundled in the TA image,
creates such a keypair without needing this source tree — run it once before
starting the server for the first time.

Ownership matters
^^^^^^^^^^^^^^^^^

The TA container runs as the image's unprivileged ``app`` user, whose uid and
gid are pinned to **999** in the ``Dockerfile``. ``private.json`` is created
with mode ``0600`` (readable only by its owner), so for the TA to read its
signing key, ``private.json`` must be owned by uid 999. The public key files
are written ``0644``, so their ownership does not matter.

The simplest way to satisfy this is to generate the keys *as* uid 999, which
is the image's default user. Create an output directory that uid 999 can write
to, then run the generator::

   mkdir -p keys
   sudo chown 999:999 keys

   docker run --rm -v ./keys:/data docker.sunet.se/inmor:0.6.1 \
     /app/inmor-keygeneration --type=RS256 --output=/data

This writes two files into the ``keys`` directory:

* ``private.json`` — the signing key, mode ``0600``, owned by uid 999
* ``publickeys/{kid}.json`` — the public JWK, mode ``0644``, named by its key ID

Mount them into the ``ta`` service read-only (see `Volume Mounts`_)::

   volumes:
     - ./keys/private.json:/app/private.json:ro
     - ./keys/publickeys:/app/publickeys:ro

The classical ``--type`` options include algorithms described in
`RFC 9864 Section 2 <https://www.rfc-editor.org/rfc/rfc9864.html#section-2>`_:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - ``--type``
     - Key
   * - ``RS256``
     - RSA 2048-bit, RSASSA-PKCS1-v1_5
   * - ``PS256``
     - RSA 2048-bit, RSASSA-PSS
   * - ``ES256`` / ``ES384`` / ``ES512``
     - EC, curves P-256 / P-384 / P-521
   * - ``Ed25519`` / ``Ed448``
     - Edwards curve (OKP)

If ``private.json`` already exists, the command refuses to overwrite it; pass
``--force`` to replace it.

.. note::

   If you cannot ``chown`` a directory to uid 999 (for example on a host where
   you lack root), generate the files as your own host user by adding
   ``--user "$(id -u):$(id -g)"`` to the ``docker run`` command. The key files
   are then owned by your host uid, so you must also add a matching ``user:``
   entry to the ``ta`` service in the compose file so the TA container runs
   under the same uid and can read ``private.json``.

.. _pqc-signing-keys:

Post-quantum signing keys
^^^^^^^^^^^^^^^^^^^^^^^^^

Both services accept the following case-sensitive JWS identifiers by default.
One composite key produces one signature containing both components.

.. list-table::
   :header-rows: 1

   * - Family
     - Values for ``--type`` and the protected ``alg`` header
   * - Pure ML-DSA
     - ``ML-DSA-44``, ``ML-DSA-65``, ``ML-DSA-87``
   * - Composite with ECDSA
     - ``ML-DSA-44-ES256``, ``ML-DSA-65-ES256``, ``ML-DSA-65-ES384``, ``ML-DSA-87-ES384``
   * - Composite with Ed25519
     - ``ML-DSA-44-Ed25519``

Pure ML-DSA uses `RFC 9964 <https://www.rfc-editor.org/rfc/rfc9964.html>`_.
For composites, confirm that peers implement
`draft-ietf-jose-pq-composite-sigs-07 <https://datatracker.ietf.org/doc/html/draft-ietf-jose-pq-composite-sigs-07>`_.
For a deployment using draft-03, follow :doc:`upgrades/0.6.1` to replace
incompatible composite keys and signed objects.

Generate a pure ML-DSA key from the source checkout::

   cargo run --release --locked --bin inmor-keygeneration -- \
     --type ML-DSA-65 --output ./keys/pure

Generate a composite key with an image built from the same checkout::

   docker build -t inmor:pqc .
   sudo install -d -o 999 -g 999 -m 0750 ./keys/composite
   docker run --rm -v "$PWD/keys/composite:/data" inmor:pqc \
     /app/inmor-keygeneration --type ML-DSA-65-ES384 --output /data

Inspect the public half of the first pair::

   jq '{kty, alg, use, kid, has_private: has("priv")}' ./keys/pure/publickeys/*.json

For routine rotation between compatible keys, confirm peer support first. Add the new
public key to the current ``publickeys/`` directory, reload both services and
run ``python manage.py regenerate_entity`` in the Admin. Allow peers to
refresh their cached JWKS. Mount the new ``private.json`` and the combined
public directory into both services and recreate their containers so they
read the new files. Regenerate the entity configuration again. Keep the old
public key available through the expiry of outstanding statements and marks.
See :doc:`guides/management-commands` for renewal and reissuance.

To check the switch, fetch your deployed configuration and verify it against
the public key you generated locally. Set ``TA_DOMAIN`` to your TA's HTTPS URL::

   curl -fsS "${TA_DOMAIN}/.well-known/openid-federation" -o entity.jwt
   uv run --locked python - <<'PYTHON'
   from pathlib import Path
   from pyjosers import JWK, jwt
   key_file, = Path("keys/pure/publickeys").glob("*.json")
   key = JWK.from_json(key_file.read_text())
   token = jwt.JWT(jwt=Path("entity.jwt").read_text().strip(), key=key, algs=[key["alg"]])
   print(token.header)
   PYTHON

Initialization Workflow
-----------------------

After deployment, initialize the Trust Anchor:

1. **Create entity configuration**::

      curl -X POST -H "X-API-Key: $INMOR_API_KEY" \
        http://localhost:8000/api/v1/server/entity

   This creates the TA's self-signed entity statement and stores it in Redis.

2. **Create historical keys JWT** (if you have rotated keys)::

      curl -X POST -H "X-API-Key: $INMOR_API_KEY" \
        http://localhost:8000/api/v1/server/historical_keys

   This creates a signed JWT containing all expired keys from ``historical_keys/``.

3. **Create trust mark types**::

      curl -X POST http://localhost:8000/api/v1/trustmarktypes \
        -H "X-API-Key: $INMOR_API_KEY" \
        -H "Content-Type: application/json" \
        -d '{
          "tmtype": "https://your-domain.example.com/trustmark/member",
          "valid_for": 8760,
          "autorenew": true
        }'

4. **Add subordinates** as they register with your Trust Anchor.

Logs and Monitoring
-------------------

View service logs::

   # All services
   docker compose logs -f

   # Specific service
   docker compose logs -f ta
   docker compose logs -f admin

For production monitoring, consider:

* Prometheus metrics export
* Centralized logging (ELK stack, Loki)
* Alerting on health check failures
