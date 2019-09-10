After DB migration, modify db.json (use db_basic.json) and run to populate the DB:

python manage.py populatedb --createsuperuser --withoutimages --defaulttemplate db_basic.json

populatedb script needs to be adjusted for empty DB for your purposes.