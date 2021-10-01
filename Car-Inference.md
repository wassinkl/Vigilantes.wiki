Takes in an array of pictures of the car and returns the best inferences of the car model, vin, and plate. 

## car_img_data
| Key | Type | Description |
| --- | --- | --- |
| img | Image | Image of the car. Must be in JPG or PNG format and must less than or equal to 10 MB. |
is_car_model_present | bool | Indicates that car model is present in the picture. |
is_plate_present | bool | Indicates that license plate is present in the picture. |
is_vin_present | bool | Indicates that vin plate is present in the picture. |


Endpoint: `POST /api/infer/`

### Request Parameters

| Key | Location | Type | Description |
| --- | --- | --- | --- |
| `data_list` | JSON | List[car_img_data] | Collection of car images with data flags |

### Response Codes
| Code | Description |
| --- | --- |
| `200 OK` | Success |
| `400 Bad Request` | Invalid Parameters |
| `413 Request Entity Too Large` | File size too large |
| `415 Unsupported Media Type` | Wrong file format or Picture formats not processable by server |

### Return Parameters
| Key | Location | Type | Description |
| --- | --- | --- | --- |
| `inferred_license_number` | JSON | CHAR(8) | The inferred license plate number of the vehicle |
| `inferred_vin` | JSON | CHAR(17) | The inferred vin of the vehicle |
| `inferred_models` | JSON | list[VARCHAR] | List of the top 3 inferences for vehicle model |
| `inferred_vin_confidence` | JSON | FLOAT | Confidence of the inference of the vin |
| `inferred_license_number_confidence` | JSON | FLOAT | Confidence of the inference of the license plate |
| `inferred_models_confidence` | JSON | list[FLOAT] | Confidence number of the top 3 inferences for vehicle model |
