hey hey heeeey! this is the con diplomat wiki, were the developers write giberish about the things they develop :v consider yourself, a rubbish duck xD. (and by "developers" what I really want to mean is: "the developer"... and by "the developer", I actually mean "little lonely army of me" suddenly, I got depressed :'v)

# Characters anatomy
## Lip syncher
this will sync the lips with a silly algorithm to the sound of it's AudioSource (every character has an audio source at the head bone).

## Blinker
this will make the blend shape corresponding to closed eyes to change periodically, so the character blinks every now and then.

## Emotion Manager
the emotion manager will manage the emotions (really?! I can't believe it! :v). When you ask it to express an emotion, it will turn off the last emotion and turn on the emotion you asked him to express.

## Vision Manager (needs improving!)
this thingy will handle the vision of the characters. The eyes and the head have a ´LookAtConstraint´ locked to a target. The head target is the eye's target, and has a SmoothDamp so the head follows the eyes smoothly. First, the eyes will lock in, and then the head (this part is perfect! it doesn't need improving). But the sphere the eyes are looking at is Lerped to the place that the character needs to see... so if the target is far away, the vision will very slow :S

## Gift Receiver (optional)
he handles the script that needs to be executed when the character gets a gift.

## NavMeshAgent
this little guy just handles the movement.

# Scripts
"scripts"... i am not talking about a generic script xD i am talking about a script in the sense of a movie. A script in this context is a game object that has one or more MonoBehaviour that inherits from ´IScriptPiece´. in ´Util.cs´ you can find a static function that ´Execute()´ all this little pieces. 

The pieces are just instructions that tell the character what to do along the script. For example, you can put in the script named "go to hell! >:(" a ´VoiceScript´ that plays an angry voice saying "go to hell modafuckah!", with a ´VisionScript´ that targets the orientation of the head of a character towards the player, and an ´EmotionScript´ that fires the emotion angry :D.

## NextTriggerer
So... every script piece has a ´NextTriggerer´, this little thingie has several properties: an event ´onFinish´ that gets fired when the piece is finished, to fire it, you have to call the function ´TriggerFinish(MonoBehaviour caller)´ (TODO: this needs a brutal refactor... a very, very, very, carefully designed refactor, because it is working the way it is coded o.o).

When you invoke ´TriggerFinish´, the thingie will wait for the delay, and then fire the event.

it has two very important and useful bools: ´triggersNext´. If true, this piece of script will tell whoever executed it that it has finished, so the executer can go on to make whatever other thing it needs to do. For example, if you set this to true in a script that is part of a Conversation (a ´Conversation´ is a collection of scripts executed one after another), when the script finishes, the Conversation will execute the next script on the list.

the another very important and useful bool is: ´waitsOnFinish´. If true, this piece of script will trigger it's... OMG... I don't even remember what this bool does!!! DX (TODO: remember what this bad boy does).

## Vision Scripts
this handles the vision! :D it is an IIterable, so it can has several targets and look at them sequentially.

When you look at a character, you can tell this little guy to look at an specific part of the character. You can choose it from the dropdown... the dropdown is a hell to mantain, but hopefully we won't get too many body parts :v

If you want to create a body part, you need to extend the enum ´HumanPartTarget´, and then extend the method ´HumanPartFinder.Find(Transform target, HumanPartTarget part)´ so it's switch/case considers the new human part.

And then you need to create an empty script with the name of the human part target, so the finder can find it :S

## Emotion Scripts
This handles the emotions. It is also an IIterable, so it can express several emotions in a sequential way.
The ´Reset´ emotion will just reset all the emotions, leaving the character with a poker face :|

## Yes/No questions
This script will make the character listen to the player's nod's and shakes.

It has 3 properties: yes, no and silence. Each one of them expect a script game object, so, when the question period of listening has finished, the script registered on the answer property will pop out from wherever it is, and become part of the script.

### Yes/No Consequences
when you say no/yes, there are always consequences! yeah, a different dialogue is fun, but something else can also change.
#### Activation
this bad guy activates things accordingly to the player's response. The activation is immediate! so make sure that the parent of this things is disabled, if you want it to look realistic ;)
