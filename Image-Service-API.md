# Introduction

The fop image service exposes endpoints for uploading and downloading images.

# Image Upload

## Request

   - URL: https://[server_url]/data/up
   - Authentication: JWT token in the Authorization header (e.g. 'AUTHORIZATION':'BEARER [JWT]')
   - Parameters - the parameters are contained in the JWT token. See [[JWT]] for details. 

# Image Download

## Request

   - URL: https://[server_url]/upload/gi (TODO: replace with ../data/down)
   - Authentication: JWT token in the Authorization header (e.g. 'AUTHORIZATION':'BEARER [JWT]')
   - Parameters - the parameters are contained in the JWT token. See [[JWT]] for details.

## Response

   - If the image is successfully retrieved then the system will return a value of 'image/jpeg' or equivalent in the Content-Type header along with the bytes comprising the image.  There will also be a custom header named Image-Info containing meta information about the image.

   - If the image cannot be retrieved then the system will return a value of 'text/html' in the Content-Type header and the payload will contain a JSON object containing error messages.

### Image-Info Header

### Error message JSON

