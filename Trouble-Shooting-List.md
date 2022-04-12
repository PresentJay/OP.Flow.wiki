* [x] `docker container 기반 django runserver시, StatReloader에서 pending되는 현상`

> [Solve] Dockerfile에서 `ENV PYTHONUNBUFFERED=1` 추가.

> [Why?] 버퍼된 데이터때문에 pending되는 것으로 보임.


* [x] `Django Secret key 노출 관련 key rotate`

> [Solve] https://django-secret-key-generator.netlify.app/ 에서 재발급

> [Why?] 원래 django-admin으로 추출한 key값은 위험함. 