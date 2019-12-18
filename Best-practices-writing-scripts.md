## Generell

Write your scripts as readable as possible. 

Your script should start with the meta data in which the author is mentioned and the function of the script.

After that you should call the lab ware you need and define what ever costume lab ware you are using. 

I would recommend thinking about where to place the lab ware. I personally like to minimize the ways between the steps and the trash while still putting things I need to calibrate more precisely into the front so it is easier for me to calibrate. 

After that I define liquid heights, how deep the tip should submerge, the used volume and how much should be transferred. Defining theses values early is important because you want to change them according to the medium you use and might have to adapt you setup. Another important thing is `pipette.start_at_tip['A1']`. After running a script once or part of it I might not want to refill the tip rack so I can just continue from a different tip.

## Command-specific
### Liquid Handling Parameters

- `pipette.transfer()` Transfers Volumes from source well(s) to target well(s). It only aspirates the volume for one step
- `pipette.distribute()` Moves a volume from one source to multiple target wells. Tries to minimize steps
- `pipette.consolidate()` Moves a volume from multiple source wells to one target. Tries to minimize steps



|  Parameter(s)  |      Options             |  Transfer Defaults |  Distribute Defaults  | Consolidate Defaults |
|:--------------:|:------------------------:|:------------------:|:---------------------:|:--------------------:|
|  `new_tip`     | `'always'`, `'never'` ,`'once'` | `'once'`             | `'once'`                | `'once'`               |
| `mix_before`, `mix_after` | `mix_before` and `mix_after` require a tuple of (repetions, volume) | No mixing | No mixing| No mixing |
| `touch_tip` | `True` or `False`, if true touch tip on both source and destination wells | No touch tip | No touch tip | No touch tip | 
| `air_gap` | Volume in uL | 0 | 0 | 0 |
| `trash` | `True` or `False`, if false return tip to tiprack | `False` | `False` | `False` | 
| `carryover` | `True` or `False`, if true split volumes that exceed max volume of pipette into smaller quantities | `True` | `False` | `False` | 
| `disposal_volume` | Extra volume in uL to hold in tip while dispensing; better accuracies in multidispense | 0 | 10% of pipette max volume | 0 | 

All the above mentioned higher level commands can also be customized using the low level commands:
- `pipette.pick_up_tip()` picks up pip from selected tip_rack. Can also specify tip_rack if you want to pick tip from different rack
- `pipette.aspirate(Volume, source)` Aspirates volume from source medium
- `pipette.dispense(Volume, target)` Dispenses volume in target well
  - well.bottom/top let you define if you want to aspirate/dispense liquids from the top of the well or the bottom. `pipette.aspirate(50, plate['B3'].bottom(4))` for example takes 50 ul from well B3 on the plate. The pipe takes the medium 4 mm above the bottom of the well. For more information take a look at the height adjustment section.

- `pipette.blow_out()` Pushes air out of the pipette at current location. It is also possible to select a location 
- `pipette.touch_tip()` Touches the tip on 4 sides 
  - Careful when the pipette is submerged in the well. It starts touching the tip at the current location which could lead to contamination of the pipette itself in a falcon for example. You can specify where it should perform a touchtip and at what speed. `pipette.touch_tip(plate['B3'], v_offset=-2, speed=10)` touches the tip 2 mm below the top of the well B3 on the plate at a speed of 10 mm/s. If the well is deeper than the tip I would recommend using pipette.move_to(well.top()) before using touch_tip. This way you make sure the pipette itself does not collide with the well walls, but only the tip. 

- `pipette.mix(repetions, volume, location)` Perform a series of `aspirate` and `dispense` commands in a row on a single location
- `pipette.air_gap(volume, height)`  Aspirates air to prevent liquid from sliding out of the pipette's tip
- `pipette.move_to()` moves the pipette to a certain location

### Height adjustment

The robot does not know the height of each liquid. If you use deep wells like falcons, it is important that you make sure the pipette is not fully submerged in the medium. It is also important that the liquid height is updated since it changes with every pipette step.

We found that good practice is to change the height every row or every column. 
For example in a 50 ml falcon the height changes ca. 9 mm every 5 ml.  If you experience problems with contaminated pipettes I recommend measuring how much the height changes every x ul and than define a function that updates the liquid height every so often. This way you work more precisely since the pipette tip does not have to be more submerged than it really needs to and you don't damage any of your equipment. For an example check out the `red_color_test.py` script.
