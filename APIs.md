# PORT 3128 APIS: [ MODBUS TCP Server ]

## Modbus Read APIs

`/api/payload` -> Realtime data fetched for PLC

## Modbus Write APIs

`/set/:parameter/:value` -> To set parameters in the PLC

# Port 3000 APIs [ Application Server ]

## Process APIs

`/onboard/:namee/:machinee/:recepiee/:batchh` -> To onboarding the user

`/api/continue` -> To load all configurations from the previous session

## Report APIs


`/report/template` -> HTML template for the report 

`/report/average/:batch/:from/:to` -> Sets the *report* object (batch, from and to) in router

`/report/average/now` -> Returns the *report* object (batch, from and to) from router

`/report/average/generate` -> Spawns puppeteer to generate the PDF

## System API

`/restart/:what` -> Used to restart either Device, pm2 service
