# FAQ #

- When I go to access an httpd website, I get error 400. But when I set `VIP_DJANGO_DEBUG=1` (sets `DEBUG = true` in `settings.py`) 
    - While this is typically due to a ALLOWED_HOSTS error, this should already be solved by default (unless you set VIP_DJANGO_ALLOWED_HOSTS to something bad, which you probably didn't). The NEXT hidden cause of this is if your hostname has an invalid character in it (such as an underscore _), then it will never be verified as an allowed host. Remove the invalid character, and try again.


- I'm switching between `setup.bsh` and `unsetup.bsh` and now I get `FATAL:  could not open shared memory segment "/PostgreSQL.1804289383": Permission denied`
    - There's a stray pipe left behind, check in `/dev/shm`. Nope that didn't work. Reboot? Yep. It shows up in `/proc/sysvipc/shm`, key `{POSTGRESPORT}001` Try [this](http://stackoverflow.com/questions/2143404/delete-all-shared-memory-and-semaphores-on-linux) next time

