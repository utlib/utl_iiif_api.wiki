Reference: https://iiif.library.utoronto.ca/presentation/v2/#!/IIIF_Image_API/UploadImage

Images can be uploaded by sending a `POST` request to `/images` with the `filename` and the base64 encoded `imageContent`. 
```json
{
  "filename": "shiba.jpg",
  "imageContent": "/9j/4AAQSkZJRgABAQEASABIAAD/2wBDAAQDAwMDAgQRsYHRYYGRj/2wBDAQQEBAYFBgsGBgsYEAYGBj/wAARCASwBLADAREAAhEBAxE...."
}
```

The images will be uploaded to the local directory where `LORIS` is configured to serve them. These settings are configured by the following variables.
```
LORIS_DIRECTORY = "/home/rajakumaj/IIIFAPI/Images/" # The base path of the system directory where LORIS stores all images. Overide this vale in production.
LORIS_URL = 'https://iiif.library.utoronto.ca/image/v2/' # The base url for images being served from Loris. Overide this vale in production.
```

(Example): Given the above settings and request, the image will be uploaded to `/home/rajakumaj/IIIFAPI/Images/shiba.jpg` and the client will receive the following response.
```json
{
  "url": "https://iiif.library.utoronto.ca/image/v2/shibu.jpg"
}
```
