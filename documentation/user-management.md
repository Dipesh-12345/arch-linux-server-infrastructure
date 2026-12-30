# User and group administration

Documented accounts: `dipesh`, `ashley`, `avery`, `evelynn`, and `james`.

Groups included `IT`, `developers`, and `testers`. Ownership and permissions were configured under `/srv`, including `/srv/http`, `/srv/dev`, and `/srv/dev/project`.

Useful checks:

```bash
getent passwd
getent group
ls -ld /srv /srv/http /srv/dev /srv/dev/project
```
