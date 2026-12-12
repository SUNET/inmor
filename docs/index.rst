Inmor Trust Anchor Documentation
=================================

Inmor is a Trust Anchor (TA) implementation for `OpenID Federation 1.1 <https://openid.net/specs/openid-federation-1_1.html>`_.
It provides a complete solution for managing OpenID Federation trust chains, subordinate entities, and trust marks.

For the changes and rollout steps in this release, see :doc:`upgrades/0.6.1`.

The system includes:

* **Trust Anchor (Rust)**: High-performance federation server handling entity statements, trust marks, and resolution
* **Collection CLI (Rust)**: ``inmor-collection`` tool that walks federation trees and populates the collection endpoint data
* **Admin Portal (Python/Django)**: REST API for managing subordinates, trust mark types, and trust marks

.. note::

   Inmor is currently under active development and is not yet production-ready.

.. danger::

   **Production Security:** Direct Admin API clients must authenticate with an
   API key. Always use HTTPS and restrict network access before exposing the
   Admin API. See :ref:`securing-admin-api` for details.

Quick Start
-----------

The fastest way to get Inmor running is with Docker Compose::

   # Clone the repository (includes signing keys for development)
   git clone https://github.com/SUNET/inmor.git
   cd inmor

   # Build and start all services
   just build
   just build-rs
   just up

   # Set a key created as described in the API key guide
   export INMOR_API_KEY="YOUR_KEY_HERE"

   # Initialize the Trust Anchor
   curl -X POST -H "X-API-Key: $INMOR_API_KEY" \
     http://localhost:8000/api/v1/server/entity
   curl -X POST -H "X-API-Key: $INMOR_API_KEY" \
     http://localhost:8000/api/v1/server/historical_keys

The repository includes development signing keys, so no key generation is needed
for getting started. For production, you should generate your own keys.

For detailed instructions, see :doc:`installation`.

Documentation Contents
----------------------

.. toctree::
   :maxdepth: 2
   :caption: Getting Started

   installation
   deployment
   reverse-proxy

.. toctree::
   :maxdepth: 1
   :caption: Upgrades

   upgrades/0.6.1
   upgrades/0.6.0
   postgresql-upgrade

.. toctree::
   :maxdepth: 2
   :caption: API Reference

   api/admin
   api/trust-anchor

.. toctree::
   :maxdepth: 2
   :caption: Configuration

   configuration

.. toctree::
   :maxdepth: 2
   :caption: User Guides

   guides/admin-ui
   guides/audit-logging
   guides/mfa
   guides/api-keys
   guides/auth-plugins
   guides/trustmarks
   guides/subordinates
   guides/management-commands

.. toctree::
   :maxdepth: 2
   :caption: Development

   releasing

Architecture Overview
---------------------

.. code-block:: text

   ┌─────────────────────────────────────────────────────────────────┐
   │                        External Clients                         │
   │                    (Federation Entities, RPs, OPs)              │
   └─────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
   ┌─────────────────────────────────────────────────────────────────┐
   │                    Reverse Proxy (nginx)                        │
   │                     TLS Termination                             │
   └─────────────────────────────────────────────────────────────────┘
              │                                        │
              ▼                                        ▼
   ┌─────────────────────┐                ┌─────────────────────────┐
   │   Trust Anchor      │                │    Admin Portal         │
   │   (Rust/Actix)      │◄──────────────►│    (Django/Ninja)       │
   │   Port 8080         │    Redis       │    Port 8000            │
   └─────────────────────┘                └─────────────────────────┘
              │                                        │
              ▼                                        ▼
   ┌─────────────────────┐                ┌─────────────────────────┐
   │       Redis         │                │      PostgreSQL         │
   │   Federation Cache  │                │   Persistent Storage    │
   └─────────────────────┘                └─────────────────────────┘

OpenID Federation Compliance
----------------------------

Inmor implements the following OpenID Federation endpoints:

* ``/.well-known/openid-federation`` - Entity configuration
* ``/fetch`` - Fetch subordinate statements
* ``/list`` - List subordinates
* ``/resolve`` - Resolve trust chains
* ``/trust_mark`` - Get trust marks
* ``/trust_mark_list`` - List entities with trust marks
* ``/trust_mark_status`` - Validate trust marks
* ``/historical_keys`` - Historical/expired key set
* ``/collection`` - Entity collection (populated by ``inmor-collection`` CLI)

Indices and tables
==================

* :ref:`genindex`
* :ref:`search`
