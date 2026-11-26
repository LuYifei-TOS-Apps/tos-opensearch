# OpenSearch for TOS 7

This package runs OpenSearch 3.10.1 as a single-node search and analytics engine. The JVM uses a fixed 512 MiB heap and the container needs additional memory for indexing. Memory mapping is disabled to support hosts with the default kernel limits.

1. Install the matching package and start it in App Center.
2. Open a Docker Manager terminal for the `proxy` service and read `/var/lib/tos-opensearch/auth/admin-password`. The username is `tosadmin`.
3. Set the OpenSearch client URL to `http://NAS-IP:19219` and configure HTTP Basic authentication. Test with `curl --user tosadmin http://NAS-IP:19219/` and enter the generated password when prompted.

Caddy authenticates requests for the one administrative account, and the OpenSearch engine listens on an internal Docker network. Every request authenticated as that account can administer indices. Keep the endpoint on a trusted private network or place it behind TLS.

The app-data directory stores indexes in `engine/` and the authentication configuration in `auth/`. Take an OpenSearch snapshot or a stopped filesystem backup before a move or uninstall. [Working with OpenSearch indexes](https://docs.opensearch.org/latest/im-plugin/)

[Privacy policy](PRIVACY.md) · [OpenSearch source and license](https://github.com/opensearch-project/OpenSearch)
