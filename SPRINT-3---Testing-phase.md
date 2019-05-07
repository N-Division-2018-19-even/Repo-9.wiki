## FUNCTIONALITY TEST
Si.no | Functions | Planned input for the function | Test procedure for checking the function | expected output for the function | actual output after testing | Pass/Fail 
---|---|---|---|---|---|---
1 | Sensing of the token by IR sensor | Insertion of token | the IR sensor should be able to detect the token as the obstacle | The IR sensor should sense the token | The IR sensor senses the token and then send the digital input to arduino | Pass 
2 | Rotation of board | Digital Input from IR sensor | The board should start rotating as soon as the the token is sensed by the IR sensor | Rotation of board | The board starts rotating when the IR sensor senses the token | Pass