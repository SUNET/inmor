Installation
============

This guide covers how to install and set up Inmor Trust Anchor for development and production use.
For an existing deployment, follow :doc:`upgrades/0.6.1` before starting
the new services.

Prerequisites
-------------

* Docker and Docker Compose
* Git
* ``just`` command runner (optional but recommended)
* ``uv`` for Python dependency management (for local development)

Installing just
^^^^^^^^^^^^^^^

``just`` is a task runner similar to ``make``. Install it using your package manager::

   # macOS
   brew install just

   # Ubuntu/Debian
   sudo apt install just

   # Arch Linux
   sudo pacman -S just

   # Using cargo
   cargo install just

Quick Installation
------------------

.. danger::

   Upgrading an existing checkout with PostgreSQL 14 or 15 data is not a
   quick-start operation. Complete :doc:`postgresql-upgrade` before running
   ``just up`` or ``docker compose up`` with this version. New installations
   with no existing database volume can continue below.

1. Clone the repository::

      git clone https://github.com/SUNET/inmor.git
      cd inmor

   The repository includes development signing keys, so no key generation
   is needed to get started.

2. Build the Docker images::

      just build

3. Build binaries::

      just build-rs

4. Start all services::

      just up

5. Set ``INMOR_API_KEY`` to a key created as described in
   :doc:`guides/api-keys`, then initialize the Trust Anchor::

      export INMOR_API_KEY="YOUR_KEY_HERE"

      # Create the entity configuration
      curl -X POST -H "X-API-Key: $INMOR_API_KEY" \
        http://localhost:8000/api/v1/server/entity

      # Create historical keys JWT (if you have any)
      curl -X POST -H "X-API-Key: $INMOR_API_KEY" \
        http://localhost:8000/api/v1/server/historical_keys

The Trust Anchor is now running at ``http://localhost:8080`` and the Admin API at ``http://localhost:8000``.

.. note::

   For production deployments, you should generate your own signing keys.
   See the `Key Generation`_ section below.

Docker Compose Files
--------------------

The project has two Docker Compose configurations:

* ``docker-compose.yml`` — **Production** configuration. Uses baked-in Docker image code,
  release builds, granian, named volumes, and only exposes the TA port.
* ``dev/docker-compose.dev.yml`` — **Development** configuration. Mounts source code for
  live reloading, uses debug builds, exposes all ports, and uses trust auth for PostgreSQL.

The ``just`` commands automatically use the development compose file. To use the
production configuration directly::

   docker compose up -d

Key Generation
--------------

The repository includes development signing keys that are ready to use.
These keys are sufficient for development and testing.

For development, generate additional thumbprint-named pairs under
``privatekeys/`` and ``publickeys/``. Each command adds files to these
directories. The active ``private.json`` is selected separately::

   just dev                          # seven classical signing keys
   just dev --pqc ML-DSA-65          # one post-quantum signing key
   just dev --pqc all                # all nine post-quantum signing keys

For production, generate a dedicated key with the bundled
:ref:`inmor-keygeneration tool <generating-the-signing-key>`.

.. _signature-algorithms:

Signature algorithms and JOSE libraries
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

All JOSE operations (JWK, JWS and JWT handling) use
`jose-rs <https://crates.io/crates/jose-rs>`_ in the Trust Anchor and
`pyjosers <https://pypi.org/project/pyjosers/>`_ in the Admin, the helper
scripts and the test suites. The Admin and Trust Anchor share the Rust
cryptographic implementation and the same federation signature algorithm allowlist.
When the Admin self-verifies an entity configuration, it allows 60 seconds of
leeway for ``exp`` and ``nbf``. The Trust Anchor checks those claims with zero leeway.

Inmor 0.6.1 uses jose-rs 0.14.0 and requires pyjosers 0.5.0 or later.
If you use composite signing keys, follow :doc:`upgrades/0.6.1` before
rolling out either service. The Admin signs timezone-aware UTC
datetimes as NumericDate values, retaining fractional seconds when present.
Statements are signed with the ``alg`` stored on the signing key. Edwards
curve keys are stored with the fully specified names ``Ed25519`` and
``Ed448``, and are signed with the ``EdDSA`` header value, which is the
identifier most federation peers understand.

The Trust Anchor applies the following rules during verification.

* When verifying entity statements, trust marks and signed JWK Sets, the
  Trust Anchor accepts the header algorithms ``RS256``, ``PS256``, ``ES256``,
  ``ES384``, ``ES512``, ``EdDSA``, ``Ed25519`` and ``Ed448``, plus the eight algorithms in
  :ref:`pqc-signing-keys`. Any other
  algorithm, including ``none``, is rejected.
* A key published with ``alg`` set to ``Ed25519`` or ``Ed448`` verifies
  statements whose header says ``EdDSA``, and the reverse. Keys of different
  curves never verify each other.
* The header ``kid`` must name exactly one key in the JWK Set used for
  verification. There is no fallback to trying other keys.
* A JWT whose payload repeats a member name is rejected before its embedded
  keys are read.
* A JWK Set with an entry that is not a valid JWK is rejected as a whole.
  Keys of an unsupported type are kept and only fail when a statement is
  signed with them.

The Admin applies this allowlist to onboarding, self-verification and renewal.
Before upgrading, check peers that previously used other pyjosers algorithms,
including ``RS384``, ``RS512``, ``PS384`` and ``PS512``. They must select an
accepted signature algorithm for these operations to succeed.

For a production server that only has the Docker image and not this source
tree, generate the signing key with the bundled ``inmor-keygeneration``
binary instead. See :ref:`generating-the-signing-key` in the deployment guide.

Directory Structure
-------------------

After installation, your directory structure should look like::

   inmor/
   ├── publickeys/           # Public keys (JWK format)
   │   └── *.json
   ├── privatekeys/          # Private keys (JWK format)
   │   └── *.json
   ├── historical_keys/      # Expired/rotated keys
   │   └── *.json
   ├── private.json          # TA primary signing key
   ├── admin/
   │   └── private.json      # Admin signing key
   ├── dev/                  # Development files
   │   ├── docker-compose.dev.yml
   │   ├── rootCA.pem        # Dev root CA certificate
   │   ├── localhost+2.pem   # Dev TLS certificate
   │   └── localhost+2-key.pem
   ├── taconfig.toml         # TA configuration
   └── docker-compose.yml    # Production compose

Verifying Installation
----------------------

1. Check that all containers are running::

      docker compose ps

   You should see four containers: ``ta``, ``admin``, ``db``, and ``redis``.

2. Test the Trust Anchor::

      curl http://localhost:8080/.well-known/openid-federation

   This should return a signed JWT containing the entity configuration.

3. Test the Admin API::

      curl -H "X-API-Key: $INMOR_API_KEY" \
        http://localhost:8000/api/v1/trustmarktypes

   This should return an empty list or existing trust mark types.

Stopping Services
-----------------

To stop all services::

   just down

To stop and remove all data (including database)::

   just down
   rm -rf db/ redis/

Development Setup
-----------------

For local development without Docker:

1. Install uv (if not already installed)::

      # macOS/Linux
      curl -LsSf https://astral.sh/uv/install.sh | sh

      # Or with pip
      pip install uv

2. Set up Python environment::

      just venv

   This runs ``uv sync --locked`` in the admin directory to create a virtual
   environment and install the exact dependency versions from ``uv.lock``.

3. Install the development root CA certificate to the system trust store.

   The repository includes self-signed TLS certificates for development
   under the ``dev/`` directory. To allow your system to trust these
   certificates, install the root CA:

   **Ubuntu/Debian**::

      sudo cp dev/rootCA.pem /usr/local/share/ca-certificates/rootCA.crt
      sudo update-ca-certificates

   **Fedora/RHEL/CentOS**::

      sudo cp dev/rootCA.pem /etc/pki/ca-trust/source/anchors/rootCA.pem
      sudo update-ca-trust

   **macOS**::

      sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain dev/rootCA.pem

   **Arch Linux**::

      sudo cp dev/rootCA.pem /etc/ca-certificates/trust-source/anchors/rootCA.crt
      sudo trust extract-compat

4. Set up Rust environment::

      cargo build --release

5. Start dependencies (Redis and PostgreSQL)::

      just up

   Or start only db and redis with the dev compose file::

      docker compose -f dev/docker-compose.dev.yml --project-directory . up -d db redis

6. Run Django migrations::

      cd admin
      uv run python manage.py migrate

7. Start the Admin server::

      uv run python manage.py runserver

8. Start the Trust Anchor::

      cargo run --release -- -c taconfig.toml

Production Deployment
---------------------

For production deployments:

1. Build or pull the Docker images::

      docker compose build

2. Configure ``localsettings.py`` with production Django settings
   (``SECRET_KEY``, ``ALLOWED_HOSTS``, ``SECURE_SSL_REDIRECT``, etc.)
   and place it in the repository root.

3. Update TLS certificate paths in ``docker-compose.yml`` to point
   to your production certificates.

4. Set ``POSTGRES_PASSWORD`` in ``docker-compose.yml`` (or use environment
   variables / Docker secrets).

5. Generate an ``MFA_ENCRYPTION_KEY`` and set it in the admin service
   environment.

6. Start services::

      docker compose up -d

The admin service runs with granian in production (``PRODUCTION=true``).
Place a reverse proxy (e.g., nginx) in front of the admin and frontend
services.

Troubleshooting
---------------

Container won't start
^^^^^^^^^^^^^^^^^^^^^

Check the logs::

   docker compose logs ta
   docker compose logs admin

Common issues:

* Port already in use - stop other services on ports 8000, 8080, 5432
* Redis not ready - wait for healthcheck to pass

Database connection errors
^^^^^^^^^^^^^^^^^^^^^^^^^^

Ensure PostgreSQL is running and healthy::

   docker compose ps db

If the database is corrupted, remove and recreate::

   just down
   rm -rf db/
   just up

Key file errors
^^^^^^^^^^^^^^^

Ensure private.json exists and is valid JSON::

   cat private.json | python -m json.tool

If the file is corrupted or missing, restore from git::

   git checkout -- private.json admin/private.json publickeys/

TLS certificate errors
^^^^^^^^^^^^^^^^^^^^^^

If you see SSL/TLS certificate verification errors when running tests or
making requests to the Trust Anchor, ensure the root CA is installed::

   # Verify the root CA is installed (Ubuntu/Debian)
   ls /usr/local/share/ca-certificates/rootCA.crt

   # If missing, install it
   sudo cp dev/rootCA.pem /usr/local/share/ca-certificates/rootCA.crt
   sudo update-ca-certificates

For other operating systems, see the root CA installation steps in the
`Development Setup`_ section above.
