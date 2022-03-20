# Realtime Gold Tracking System: RGTS
1. GC staff login to GTS
> POST /rgts-auth/v1/login
> DELETE /rgts-auth/v1/logout

2. GC staff create a transaction
> POST /rgts-service/v1/transfer

3. GC staff update a transaction (if any)
> PUT /rgts-service/v1/transfer/<id>

4. GC staff submit to a box, the transaction was issued in GSeller
PATCH /rgts-service/v1/transfer/<id> [box_id]
GET /rgts-service/v1/transfer/<id>/print
POST /gseller-service/v1/transfer (status = issue)

5. GC staff install IoT to a box
PATCH /rgts-service/v1/transfer/<id> [iot_device_id]
POST /rgts-service/v1/transfer/<id>/checkout
PATCH /gseller-service/v1/transfer/<id> (status = ready to ship)

## Gold tracking system mobile: GTSMobile
6. Driver login to GTS using GTS Mobile, start a delivery job
POST /rgts-service/v1/delivery [driver_id, car_id, route_id]

7. Driver scan QR to check-in a box to a car
POST /rgts-service/v1/delivery/<id>/checkin [qrcode]

8. Driver scan QR check-out a box
POST /rgts-service/v1/delivery/<id>/checkout [qrcode]

## Gold tracking system IoT
9. IoT send the location to GTS along the way
POST /rgts-service/v1/tracking [device_id, location]

# Gold Seller system: GSeller
10. GSeller staff login to GSeller system
POST /gseller-auth/v1/login
DELETE /gseller-auth/v1/logout

11. GSeller staff scan QR to check-in a box
POST /gseller-service/v1/transfer/<qrcode>/checkin

12. GSeller staff submit a detail to GSeller system
POST /gseller-service/v1/transfer/<qrcode>/confirm
POST /rgts-service/v1/transfer/<qrcode>/confirm

13. Display dashboard
GET /rgts-service/v1/transfer/