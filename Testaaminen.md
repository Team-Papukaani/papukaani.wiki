Yhden kansion test-keissien ajo:

    ./manage.py test papukaaniApp.tests.lajistore_object_tests -v 3 --failfast

Yhden test casen ajo:

    ./manage.py test papukaaniApp.tests.lajistore_object_tests.testDevice.TestDevice -v 3 --failfast

Yhden testin ajo:

    ./manage.py test papukaaniApp.tests.lajistore_object_tests.testDevice.TestDevice.test_create_and_delete -v 3

* Optio `-v 3` tarkoittaa että ajon aikana tulostuu mahdollisimman paljon tietoa siitä mitä tapahtuu testien ajon aikana.
* Optio `--failfast` tarkoittaa että testien suoritus loppuu kun jokin testi ei mene läpi.
* Optiolla `--visible` saa seleniumin selaimen näkymään kun se tekee testit

----

Jos testit eivät mene läpi, vika ei välttämättä ole koodissa. Kokeile seuraavaa:

  1. poista kansiosta `papukaaniApp/migrations/` kaikki migraatiot paitsi "initial"   
  2. poista tiedosto `db.sqlite3`  
  3. tee `./manage.py makemigrations` ja sitten `./manage.py migrate`

Ja sitten kokeile uudestaan.

----

Coverage-infoa:
````
coverage run manage.py test -v 3
coverage report
coverage html #tekee coverage-kansion jossa index.html avaa raportin jossa pääsee porautumaan syvemmälle
coverage erase #poistaa vanhat tulokset
````

