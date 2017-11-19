# How to update civic_calendar2 with civic_calendar data
1. Log in to `civic_calendar` on live `django110` server, use Django utility `dumpdata` to export `Entity`, `Location` model data. Probably won't need to export `Jursidiction` (unless there's been a new city/town added).
```bash
$ python manage.py dumpdata civic_calendar.entity --format=json --indent=2 --settings=django_root.settings.production > civic_calendar.entity.json
```