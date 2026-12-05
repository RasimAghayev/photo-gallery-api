# The database image of the compose stack of photo-gallery-api.
#
# The service builds from this file instead of pointing at a registry image
# (R91). The base image is pinned by digest.

FROM mysql:26.10@sha256:144d9b5b956be348519c6f034d80eb62757c737a5b8991fb4e49bb941b28939d

# The data directory is a bind mount from var/mysql, so the permissions of the
# mount point are set on the host side.
WORKDIR /var/lib/mysql
