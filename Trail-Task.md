### Description of how it works
. . .
Two different cars are used to get participants from the start to the finish. Car: participants use the mouse to drag cylindrical object across finish line while staying on track. VR_Car: participants drive car along track towards finish line.

### List of JSON parameters
| Key | Value | Description |
|-----|-------|-------------|
|per_block_n| int| # of trials per block|
|exp_record_score| boolean| records the # of errors participants makes across the experiment|
|per_block_hand | string| records which hand the participant uses on each block|
|per_block_type| string| the kind of trial that participants will deal with (rotation or no rotation)|





Setup:

* startPoint and endPoint of gates are set
* Place midway triggers inbetween start and end point (ensuring participants don't cut corners)
* Checks JSON optional parameters if "vr" exists
*Sets track colliders for car collision

Step 0:

. . .
* 

### Tracked Parameters

### Logged Parameters

### Public Functions