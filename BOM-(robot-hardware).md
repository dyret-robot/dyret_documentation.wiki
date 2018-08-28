We try to use as many commercial off the shelf components as possible, but have marked any ``custom parts``. Links to individual parts will be added here as they are updated to new versions.

## Body:

### Robot base:

We are using carbon fiber tubes for structural strength:
  * 1m x (12mm, 8mm, 6mm, and 3mm) carbon fiber tube
  
Each corner of the base needs a two body part either milled in aluminum or 3d printed:
  * 4 x ``dyret_servoConnector``

### Coxas:
  * 4 x Dynamixel FR05-H101 set (for MX64)
  * 4 x Dynamixel FR08-H101 set (for MX106)

### Femurs:
  * 4 x ``LA2_motorHolder``
  * 4 x ``topConnector``
  * 4 x ``encoderHolder``
  * 4 x ``sprocket_large``
  * 4 x ``sprocket_small``
  * 4 x ``leadHolder``
  * 4 x ``LA2_sheath``
  * 4 x ``dyret_leadScrewNut``
  * 2 x ``cableCarrierHolder``
  * 2 x ``cableCarrierHolder_mirrored``
  * 4 x ``cablePlate``
  * 1 x Dynamixel FR05-S101k
  * 1m x IGUS TS-04-07 linear guide rail
  * 8 x IGUS TW-04-07 carriage
  * 1m x ANSI 25-1 roller chain
  * 50cm x Thomson lead screw SPR6x1M-11.81
  * 4 x Thomson lead screw nut SB6x1M
  * 750mm x IGUS EChains 03.05.010.0 cable carriers
  * 4 x IGUS 03.05.12Z cable carrier mounting bracket set

### Tibias:
  * 4 x ``motorHolder_LA3``
  * 4 x ``topConnector``
  * 4 x ``encoderHolder``
  * 4 x ``sprocket_large``
  * 4 x ``sprocket_small``
  * 4 x ``leadHolder``
  * 4 x ``LA3_sheath``
  * 4 x ``dyret_leadScrewNut``
  * 2 x ``cableCarrierHolder_LA3``
  * 2 x ``cableCarrierHolder_LA3_mirrored``
  * 4 x ``LA3_optoAdapter``
  * 4 x ``optoForceAdapter``
  * 4 x ``toe``
  * 1 x Dynamixel FR08-H101_part
  * 1.5m x IGUS TS-04-07 linear guide rail
  * 8 x IGUS TW-04-07 carriage
  * 1m x ANSI 25-1 roller chain
  * 60cm x Thomson lead screw SPR6x1M-11.81
  * 4 x Thomson lead screw nut SB6x1M
  * 1.25m x IGUS EChains 03.05.010.0 cable carriers
  * 4 x IGUS 03.05.12Z cable carrier mounting bracket set

## Motors and electronics:
We are using commercially available servos from Dynamixel for all rotational joints:
  * 4 x MX64 (for the coxa)
  * 8 x MX106 (for the femur and tibia)

We are using simple brushed DC motors for the prismatic joints.
  8 x Como Drills 944D geared brushed DC motor, 29rpm 2500gcm

We are using some encoders we had lying around, but any analog output encoder can be used plug and play, and the code can easily be modified to support quad-encoders:
  8 x US Digital MA3-A10-125-D

### Other:
In addition to these parts, there are various metric screws, nuts, loctite, cables etc. Please contact us if you intend to duplicate parts of the hardware build and have any questions.

## Price:
Price will be very dependent on how you make your parts (3d print or mill), and what you make them out of. Servos and other electronics can also be chosen freely. We have tried making a short list for a (very) rough estimate:

Dynamixel servos: 4300USD
Dynamixel aluminum brackets: 300USD
DC motors: 300USD
Arduino and custom board: 100USD
Mechanical parts: 1000USD
Electronics: 500USD

Total rough estimate: 6500USD