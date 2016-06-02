see: <https://github.com/boilermake/podpod>

Pod scan request: 

POST to /v1/pods/scan

params: 
- `code` is the barcode scanned
- `pod_token` as per `.env`
- `pod_id` is the pod identifier as per the `pod` table