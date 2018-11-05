##  All code details   

### GET http://localhost:4000/api/promo&limit=20&offset=0 

 

## Any particular code details  

### GET  http://localhost:4000/api/promo/{code} 

 

## Creating the promo codes 

### POST  http://localhost:4000/api/promo 

Request Body 

 { 
  "radius": 50, 
  "promo_num": 50, 
  "event_location": { 
    "lat": 28.2514, 
    "long": 77.8539 
  } 
} 

**Radius** in km, can give any floating number too like **0.5 or 7.25** etc 
**Promo num :** the numbers of promo codes you want to generate 
**Event location** is the locaiton where event is happening , put event location in lat long format   

 

##  Deactivate code  

### DELETE  http://localhost:4000/api/promo/{code}  

## Activate code if deactivated

### PUT  http://localhost:4000/api/promo/{code} 

## validate code 

### POST  localhost:4000/api/promo/{code} /validate 

Request body 
{ 
  "source": {"lat": 27.8974, "long": 78.088}, 
  "destination": {"lat": 28.4070, "long": 77.8498} 
} 

# try changing the lat, long values you will get the respective response about code.  