ใน folder mis2018 รัน

```
heroku run flask shell
```

บน flask shell รัน

```Python
>>> from app.main import db
>>> from app.staff.models import StaffAccount
>>> acnt = StaffAccount.query.filter_by(email='soontree.niy').first()
>>> acnt.password = 'mumtmis2020'
>>> db.session.add(acnt)
>>> db.session.commit()
>>> exit()
```