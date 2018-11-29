Outbreak Zville is realistic simulation of zombie virus spread in village settings.  
Simulation predicts that it takes around one hour for zombie virus to wipe out a village of size 200-2500. 
 
When I saw what I typed below... I grabbed my own head. I admit its hell for me to understand my own code... 
I mean it works like a charm and is consistent but to understand it and remember what is what ... ehh  
I will rewrite whole simulation as v0.3 :  
- with more accessible code layout (algorithm, status update, screen update)
- designed properly ( design first, coding next - not other way)  
- using Object Oriented Programming, custom classes maybe will make it easier
- accessible user interface (I plan pysimplegui windows for now, but ultimately this is meant to be online web sim)
- better documented, I hope  

Zombie virus type: Romero's LH (latency happy).
```
'simulation reality input data':Virus Romero's LH:

virus spread algorithm:

zombie speed = 3.22 kmh:ref:start_zville:200
average distance between each home = 25m::ref:start_zville.py:206
delay factor = 4  # average speed is divided by that number to account for obstacles like: need to shatter defences in home
                  # e.g zombie-average-speed =  0.805 kmh (115s between attacks: 25m distance

    zombie have to go 25 meters in order to carry out next attack:ref:start_zville.py:206
    time it takes is 23 rounds (115s): 25meters distance / (zombie-speed-per-round / obstacle factor) -> (4.45/4)  -> round-up(25/1.11) = 23 rounds

minimum amount of zombies to attack house = 1 + 3 per cell:ref:zville.py:326
amount of villagers defending per house = (population / healthy cells * attacked cells) = ~4
            :ref:zville.py:338, 509  # grid is tailored to population size ensuring minimum 4 humans per cell,

fight rooster:
zombies = all of them
 VS.
defenders = 4 * number-of-homes-attacked-this-time

general fight() algorithm:

- infection time: 60s (wounded victim turns to zombie immediately when infection time is up,
                       infected human functions like normal):ref:zville.py:380-427

- 1zombie-1human odds per 5s fight round():
    65% both survive, 15% zombie pulped, 20% human die-new-zombie-raise, 40% human infected:ref-zville.py:361-433

family_fight() algorithm:

- family is attacked next round after its grid tile is claimed by infected. If they survive the attack
    they keep fighting next wave each time after villagers-zombies fight is calculated.

- zombie-human survival per fight round():
    chances are slightly favoring family since zombie power for a round is 4-9 and family power is
    3-11. Difference in power is applied as damage.

    Details:
    Zombie attacks random family member. His power is 3+k6roll compared with human power (2-5)+k6roll.
    Power difference number is amount to be removed from loser's HP. HP <= 0 removes from fight as dead/pulped.
    Fight goes on each round until all members of opposing team are removed. No infection implemented, but also no
    aim to head needed.

    1. zombie stats (3 power, 6 HP):ref:zville.py:75, human stats (2-5 power, 2*power HP):ref:zville.py:265
    2. each zombie attacks random family character
    3. power struggle number:=A-B, A=(zombie: 3+random(1,6)), B=(human: pregenerated(2,5) + random(1,6))
    4. HP change = absolute_number(A-B), applied to: min(A,B), if HP<=0 -> dead/pulped
```