# Realtime Gold Tracking System: RGTS
1. GC staff login to GTS
> POST /rgts-auth/v1/login

> DELETE /rgts-auth/v1/logout

2. GC staff create a transaction
> POST /rgts-service/v1/transfer

3. GC staff update a transaction (if any)
> PUT /rgts-service/v1/transfer/<id>

4. GC staff submit to a box, the transaction was issued in GSeller
> POST /rgts-service/v1/transfer/<id>/checkout [box_id]

> GET /rgts-service/v1/transfer/<id>/print

> POST /gseller-service/v1/transfer (status = issue)

## Gold tracking system mobile: GTSMobile
6. Driver login to GTS using GTS Mobile, start a delivery job
> POST /rgts-service/v1/delivery [driver_id, car_id, route_id, iot_id]

7. Driver scan QR to check-in a box to a car
> POST /rgts-service/v1/delivery/<id>/checkin [qrcode]

> PATCH /gseller-service/v1/transfer/<id> (status = ready to ship)

8. Driver scan QR check-out a box
> POST /rgts-service/v1/delivery/<id>/checkout [qrcode]

> PATCH /gseller-service/v1/transfer/<id> (status = arrived)

## Gold tracking system IoT
9. IoT send the location to GTS along the way
> POST /rgts-service/v1/trackings [device_id, location]

# Gold Seller system: GSeller
10. GSeller staff login to GSeller system
> POST /gseller-auth/v1/login

> DELETE /gseller-auth/v1/logout

11. GSeller staff scan QR to check-in a box
> POST /gseller-service/v1/transfer/<qrcode>/checkin

> POST /rgts-service/v1/transfer/<qrcode>/receive

12. GSeller staff submit a detail to GSeller system
> POST /gseller-service/v1/transfer/<qrcode>/confirm

> POST /rgts-service/v1/transfer/<qrcode>/confirm

# Display dashboard
> GET /rgts-service/v1/trackings //default 1min

> GET /rgts-service/v1/trackings?routeId=&dateFrom=<yyyyMMddTHH:mm:ss>&dateTo=<yyyyMMddTHH:mm:ss>

> GET /rgts-service/v1/cashsummary //default 1min

> GET /rgts-service/v1/cashsummary?dateFrom=<yyyyMMddTHH:mm:ss>&dateTo=<yyyyMMddTHH:mm:ss>

# GAE Report
Set scheduler, call to an api to generate the report and upload file
> GET /rgts-service/v1/cashreport?range=daily