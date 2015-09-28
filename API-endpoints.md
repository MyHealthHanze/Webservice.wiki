## List of API endpoints

The base url of the API is [https://myhealth-hanze.herokuapp.com/api/v1/](https://myhealth-hanze.herokuapp.com/api/v1/)

_User_

* POST `/user/login` - Logs in the user, given the params _email_ and _password_.
* PUT `/user/password` _(protected)_ - Changes the password of the user, given the params _old_password_ and _new_password_.

_ECG measurements_

* GET `/measurement/ecg` _(protected)_ - Gets the ECG measurements.
* POST `/measurement/ecg` _(protected)_ - Posts the ECG measurements, given measurementValue and measurementDate.
* DELETE `/measurement/ecg` _(protected)_ - Delete the ECG measurement, given a measurement id.

_Blood pressure measurements_

* GET `/measurement/bloodpressure` _(protected)_ - Gets the blood pressure measurements.
* POST `/measurement/bloodpressure` _(protected)_ - Posts the blood pressure measurements, given measurementValue and measurementDate.
* DELETE `/measurement/bloodpressure` _(protected)_ - Delete the bloodpressure measurement, given a measurement id.

_Pulse measurements_

* GET `/measurement/pulse` _(protected)_ - Gets the pulse measurements.
* POST `/measurement/pulse` _(protected)_ - Posts the pulse measurements, given measurementValue and measurementDate.
* DELETE `/measurement/pulse` _(protected)_ - Delete the pulse measurement, given a measurement id.