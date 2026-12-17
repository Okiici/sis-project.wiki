# Bash Orchestration

Scripts (start.sh, stop.sh, reset.sh, status.sh, push.sh) use set -euo pipefail, trap cleanup, and pg_isready without Docker Compose.
