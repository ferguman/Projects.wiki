# Introduction

The fop infrastructure needs a secure way for sub-components to send stateless requests to other sub-components. For example the image upload application exposes image upload and download functionality.  The image upload application can be found within the [[fws|https://github.com/ferguman/fws]] project.   These requests need to be secure.  JWT is used to provide this security specifically providing authentication of the requests.  

This document describes the required content of JWT claims.

# Image Upload JWT Claims

Make sure the organization, device, etc data is consistent and the organization is                                   
authorized to upload images. 

| claim     | Interpretation    | fop useage                                                                  |
|-------------------------------------------------------------------------------------------------------------|
|iss        | Issuer            | The device id (a guid) of the requesting system.                            |                                                                             


|           |                   |                                                                             |

                                                                      
# Here are the JWT claims. Check the latest code as this info will no doubt go out of date.                           
#   'iss':device_id,           #Issuer -> This mvp is the issuer. Use it's secret key to authenticate.                
#   'aud':fop_jose_id,         #Audience -> identifie the cloud provider that will receive this claim.                
#   'exp':issue_time + 60,     #Expiration Time                                                                       
#   'sub':camera_device_id,    #Subject -> This mvp's camera is the subject                                           
#   'nbf':issue_time - 60,     #Not Before Time                                                                       
#   'iat':issue_time,          #Issued At                                                                             
#   'jti':str(uuid4()),        #JWT ID -> Don't accept duplicates by jti                                              
#   'sig_key_id':hmac_secret_key_id                                                                                   
#   'file_hash':file_hash,                                                                                            
#   'file_dt': file_datetime                                                                                          
#                                                                                                                     


 
