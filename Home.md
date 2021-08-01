Welcome to the UniversityApplication wiki!

Code Rule:
• Follow the coding standards: https://www.python.org/dev/peps/pep-0008/

Filenames should be all lowercase, with underscores if that improves readability. Similarly, directory names should be all lowercase, without underscores if at all avoidable. To put that another way...

Do This: awesomething/data/load_settings.py
NOT This: awesomething/Data/LoadSettings.py

Logging:
• Logging is a must for every action performed by your code use the python logging library for this.

Structure Example:
* .
* ├── Dockerfile  (1)
* ├── Makefile  (2)
* ├── README.md
* ├── docker-compose.yml  (1)
* ├── license.txt
* ├── mypy.ini
* ├── requirements.txt
* ├── src  (3)
* │   ├── allocation
* │   │   ├── __init__.py
* │   │   ├── adapters
* │   │   │   ├── __init__.py
* │   │   │   ├── orm.py
* │   │   │   └── repository.py
* │   │   ├── config.py
* │   │   ├── domain
* │   │   │   ├── __init__.py
* │   │   │   └── model.py
* │   │   ├── entrypoints
* │   │   │   ├── __init__.py
* │   │   │   └── flask_app.py
* │   │   └── service_layer
* │   │       ├── __init__.py
* │   │       └── services.py
* │   └── setup.py  (3)
* └── tests  (4)
*     ├── conftest.py  (4)
*     ├── e2e
*     │   └── test_api.py
*     ├── integration
*     │   ├── test_orm.py
*     │   └── test_repository.py
*     ├── pytest.ini  (4)
*     └── unit
*         ├── test_allocate.py
*         ├── test_batches.py
*         └── test_services.py