# Cloud 9 Jumpers

A horse riding game that runs in a web browser, on a computer or a phone.

- **Jumper courses:** Angelstone (a figure 8 in the sand), Ocala (a night stadium), Spruce Meadows (a huge grass ring) and the Royal Winter Fair (a tight indoor ring)
- **Eventing courses:** Kentucky (hills, logs and water), Badminton (through the lake), Burghley (steep hills) and Luhmühlen (through the forest)
- **Make your own:** each player can create one horse and one rider. They stay on that device, and the leaderboard only says "own horse" or "own rider"
- **Off to the arena:** the rider arrives by golf cart or scooter before each round, with Niko chasing behind and barking
- **Barrel race:** a bonus round. Finish a course with 16 faults or fewer to earn one go
- **Mini games:** one comes up after every two rides, barrel races included. They take turns: Muck the Stalls, Late for the Ring!, Fly Season!, Drag the Ring!, One Trip!, Stack the Shavings!, Back It Up!, Pull the String!, Pay your show bills, Feed Time!, Where Are My Keys?!, Turnout Time! and Load the Dogs!
- **Muck the Stalls:** keep up with the mess until the stall is clean
- **Feed Time!:** watch each horse's grain recipe, then put the ingredients in the bucket in the same order
- **Pay your show bills:** turn over a card to see what you're selling. It's just for laughs and never changes a score
- **Where Are My Keys?!:** dig through a messy car to find your keys in 20 seconds. This one's just for laughs too
- **Find the Alfalfa:** taking a break for now. Steer a loose horse through a hay maze that's different every time
- **Fly Season!:** aim the fly spray and clear the flies off your horse, but not its face
- **Back It Up!:** back your truck and trailer into the last spot. It steers like a real trailer
- **Late for the Ring!:** race a golf cart across the showground before the gate closes
- **Drag the Ring!:** clear the jumps, then pull a harrow behind the tractor until the hoofprints are gone
- **One Trip!:** push an overloaded wheelbarrow to the manure pit without spilling it, while your arms get longer and longer
- **Stack the Shavings!:** fit falling bags of shavings together until the stall is bedded
- **Hidden surprises:** a few jokes for horse people are tucked around the game. They never change a score

- **Farm dogs and cats:** Buddy and Bailey get loose in the golf cart, truck parking and Drag the Ring games, on the ride to the ring and in the warm-up ring. Beans and Father Murphy, the barn cats, turn up on the home page and in the barn games
- **Animals to earn:** Sir Trots Alot, a very small pony, after 50 finished rides, Taco the Donkey after 75, and a unicorn after 100. Barrel races and retired rides do not count. They jump just like the others. The numbers are in `EARNED`
- **Turnout Time!:** dress a horse in its boots, blanket, mask and halter without getting nipped, then lead it past the good grass to the paddock
- **Load the Dogs!:** call Buddy, Niko, Bailey and Korra into the truck before time runs out, in spite of the poop, the sticks and the squirrel. Lola isn't coming. Lola is fine
- **Tack Box:** at the bottom of the main page, with the player's name on it. Every mini game can be played there just for fun, without changing rides, ribbons or turns. Find the Alfalfa is only in here
- **Victory gallop:** whoever comes 1st gets a lap of the ring with their red ribbon, and Niko running behind
- **Results:** every round is a class against 9 made-up pairs, and a results page lists where everyone placed before asking about another ride.
- **Ribbons:** these use Canadian colours (red for 1st) and hang on the stall wall under My ribbons
- **Tack shop:** every Monday, last week's prize money, plus $25 for each finished prize ride, less some show bills, goes in the player's purse. They can buy tack and clothes, wear them, and keep them in a tack room. It never changes a score
- **Logging in:** players make up a name and a password, with no email. Their ribbons, best rounds, and own horse and rider are backed up privately, so they can log in on any phone. A locked-out player can be let back in with a one-time code made in Firebase
- **Leaderboards:** all-time bests for every course, plus weekly pretend prize money. Each day one Jumper course and one Eventing course are featured. Each player gets 5 entries a day on each of those two, their scores post by themselves, and their best one counts. Those two and the barrel race pay the top 10, and the biggest total from Monday to Sunday (Toronto time) wins the week

The courses are named after famous venues for fun. This game isn't connected with them.

## Controls

| | Keyboard | Phone |
|---|---|---|
| Steer | Left and right arrows | Left, Right |
| Change speed | Up and down arrows | Faster, Slower |
| Jump | Space | Jump |

## Changing the game

Everything is in `index.html`. The numbers that are easiest to change, such as faults and time limits, are near the top of the script under `SETTINGS`, and the courses are under `THE COURSES`.
