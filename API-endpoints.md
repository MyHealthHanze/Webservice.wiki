## List of API endpoints

The base url of the API is [https://myhealth-hanze.herokuapp.com/api/v1/](https://myhealth-hanze.herokuapp.com/api/v1/)

_User_

* POST /user/login - Logs in the user, given the params _email_ and _password_
* GET /user _(protected)_ - Gives the user object of the logged in user
* PUT /user/password _(protected)_ - Changes the password of the user, given the params _old_password_ and _new_password_

_Measurements_

* GET /measurement/ecg _(protected)_ - Get the ECG measurements
* POST /measurement/ecg _(protected)_ - Posts the ECG measurements, given the params of the DB table

* GET /measurement/bloodpressure _(protected)_ - Get the blood pressure measurements
* POST /measurement/bloodpressure _(protected)_ - Posts the blood pressure measurements, given the params of the DB table

* GET /measurement/pulse _(protected)_ - Get the pulse measurements
* POST /measurement/pulse _(protected)_ - Posts the pulse measurements, given the params of the DB table