# Docker Compose

Compose manages multiple containers.

## Required Data
- image/build – service origin
- ports – host ↔ container mapping
- environment – configuration
- volumes – persistence or code mount
- depends_on – order of startup

Memory Trick:
IMAGE → PORTS → ENV → VOLUMES → DEPENDS
