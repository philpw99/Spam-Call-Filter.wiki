# Welcome to the Spam-Call-Filter wiki!

## [Requirement and Installation](https://github.com/philpw99/Spam-Call-Filter/wiki/Requirement-and-Installation)

### Screen 1: Here you will see the call coming in and the policies that applied to those numbers.

<img src="https://user-images.githubusercontent.com/22040708/200229604-215ab5f9-e760-473e-b907-e42ed8633f01.png" width=500 />

### Screen 2: Here you will see the rules list.

<img src="https://user-images.githubusercontent.com/22040708/200229980-c32a82e0-41bd-41e2-b4ea-8f7dd624c318.png" width=500 />

Each rule has a number pattern and a policy. Number pattern determines which call the rule will be used. Policy is the action the program will take for the phone number that fits the pattern.
So far I make the pattern very simple
* Phone calls that start with certain numbers.
* Phone calls that end with certain numbers.
* Phone calls that is exactly the match.
Right now the number patterns are designed for the US 11 digit code, like "18881234567". If you need a different pattern for your country, please create an Issue for me.

### Screen 3: The modem log

<img src="https://user-images.githubusercontent.com/22040708/200230714-b708c5fe-d729-4824-ba52-577bb0157472.png" width=500 />

Here you can try to send your own AT commands to the modem and get the response. Or you can see the modem response codes without entering the monitor mode.
I used "<|" to mark the end of each line that I received.


