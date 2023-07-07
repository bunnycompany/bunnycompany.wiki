dreambunny.farm launch (June 10th)
-
Free website, minimal data logging, trying to see what people are into and what verticals I should optimize for. Also collecting samples of abusive content that violates the OpenRAIL license terms.


optimizations to the backend (late June)
-
Adding the second Jetson into the mix with a new frontend (dreambunny.studio) and serving content with proper StableDiffusion optimizations to use the least amount of RAM without compromising speed too much with constant swapping.


filtering obscene and illegal results (early July)
-
Using what I learned from the early days of launch and installing the DiffusionDefender extension, I've created a naive blacklist and replacement list to try and prevent some of the more offensive content as well as adding a popup that warns about the 18+ NSFW nature of the website and redirect users who aren't over 18. (This part still doesn't work even though the JavaScript should fire and is legal)


better queue visualization (mid July)
-
Currently the biggest issue I see with the user experience is the queue is entirely hidden, you cannot see how many people are in the queue despite automatic1111 having an API that could be queried for that purpose. I'm curious if I have somehow disabled the queue and how huggingface spaces show it. Beyond that I would love to tear our the UI elements that aren't being used and make a slightly more aesthetic interface. It's currently passable on mobile but looks awkward on desktop. Not high priority.


analytics and user accounts (late July)
-
Adding custom analytics code to log IP+prompts to get nice localized results for which countries and verticals stand out in the data. Will also make it easier to ban users that attempt to cheat the blacklists potentially even ipbanning them. Should be pretty straightforward to keep user images around until hitting constraints around too many users storing the images.


public gallery and search (August launch)
-
There's already an image gallery on a secret domain, with fuzzy search and tag based search. Would love to expose that as long as I make sure there's no bad content in there first and that reporting images should be an easy click away.


chatbots and personalities (mid August alpha test)
-
Using something like RWKV as a base, make a rudimentary character.ai clone that lets people talk to the models an unlimited amount. With the ultimate goal of being able to export this offline and them having permanent access to their virtual friends.


tag based input interface to make it easier to use (tbd)
-
Refining the tags mentioned above and creating a good whitelist and randomizer function for people to have an easier time writing prompts


HD and custom tuned models with SDXL base (later this fall)
-
I have a large dataset of photos that can be used for training data. A matter of time and energy here