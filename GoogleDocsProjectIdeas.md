<!----- Conversion time: 2.87 seconds.


Using this Markdown file:

1. Cut and paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β17
* Sun Nov 03 2019 19:49:42 GMT-0800 (PST)
* Source doc: https://docs.google.com/a/sim.ms/open?id=118PXGKsoWEOEHr0E7VlXan3SASkGPZJYvVTUoOTVwyc
* This document has images: check for >>>>>  gd2md-html alert:  inline image link in generated source and store images to your server.

WARNING:
You have 2 H1 headings. You may want to use the "H1 -> H2" option to demote all headings by one level.

----->


<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 1; ALERTS: 3.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p><a href="#gdcalert1">alert1</a>
<a href="#gdcalert2">alert2</a>
<a href="#gdcalert3">alert3</a>

<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>



# Science Project Ideas



1. Machine learning
    1. Vision
        1. Classifying
        2. Counting
        3. 
    2. Game
        4. Tic-Tac-Toe
            1. Reading board state
            2. Making moves
        5. Other board games?
        6. Other video games?
            3. Note that ML for a game in Unity doesn’t need vision because it can use data from the game directly. This could simplify the ML part
            4. NES playing
    3. Other decision-making?
2. Other ideas?


# September 25, 2019: New Project Goal

Implement a machine learning tool that learns to play NES Balloon Fight.



*   Use “OpenAI Gym” and related resources


## Machine learning resources



1. [https://www.google.com/search?q=nes+playing+machine+learning+github&oq=nes+playing+machine+learning+github&aqs=chrome..69i57.8823j0j7&sourceid=chrome&ie=UTF-8](https://www.google.com/search?q=nes+playing+machine+learning+github&oq=nes+playing+machine+learning+github&aqs=chrome..69i57.8823j0j7&sourceid=chrome&ie=UTF-8)
2. [https://gym.openai.com/](https://gym.openai.com/)
3. [https://pypi.org/project/gym-super-mario-bros/](https://pypi.org/project/gym-super-mario-bros/)
4. [https://becominghuman.ai/getting-mario-back-into-the-gym-setting-up-super-mario-bros-in-openais-gym-8e39a96c1e41](https://becominghuman.ai/getting-mario-back-into-the-gym-setting-up-super-mario-bros-in-openais-gym-8e39a96c1e41)
5. [https://www.statworx.com/at/blog/using-reinforcement-learning-to-play-super-mario-bros-on-nes-using-tensorflow/](https://www.statworx.com/at/blog/using-reinforcement-learning-to-play-super-mario-bros-on-nes-using-tensorflow/)

    **This looks like it might be a good solution from the beginning:**

6. [https://medium.com/aureliantactics/integrating-new-games-into-retro-gym-12b237d3ed75](https://medium.com/aureliantactics/integrating-new-games-into-retro-gym-12b237d3ed75)


## Steps to Take:



1. Install Anaconda Python Suite
2. Install Spyder
3. Install OpenAI Gym

**<span style="text-decoration:underline;">Today: September 28, 2019</span>**



*   Search and watch videos about OpenAI Gym
*   Be able to explain what you understand “reinforcement learning” means to Dad
*   Try following some examples if you’d like

<span style="text-decoration:underline;">Today: October 3, 2019</span>



*   <span style="text-decoration:underline;">Interesting links:</span>
    1. [http://www.ehrenbrav.com/2016/08/teaching-your-computer-to-play-super-mario-bros-a-fork-of-the-google-deepmind-atari-machine-learning-project/](http://www.ehrenbrav.com/2016/08/teaching-your-computer-to-play-super-mario-bros-a-fork-of-the-google-deepmind-atari-machine-learning-project/)
    2. [https://ml4a.github.io/ml4a/how_neural_networks_are_trained/](https://ml4a.github.io/ml4a/how_neural_networks_are_trained/)
*   Idea: Teach it to play balloon fight in different ways:
    3. Just looking at the screen
    4. Looking at the screen plus some internal position and velocity states
        *   Note you need to know how to add a way to look into internal states ([https://retro.readthedocs.io/en/latest/integration.html#game-integration](https://retro.readthedocs.io/en/latest/integration.html#game-integration))
    5. Looking at internal states only
*   Which way learns the fastest? Which way plays the best?
*   Can you make a 2-player opponent? 

**_Retro Gym already has a way to connect to Balloon Fight! Let’s get that working on your account ASAP._**



*   Question: Can we “teach” it to play by examples? Using supervised learning techniques you give it your own inputs to study. Play the game yourself while the network learns pairs of {state, control} values.

<span style="text-decoration:underline;">Today: October 6, 2019</span>

Maybe try Atari Breakout environment 



*   Video with no frame skip
*   Ram only

<span style="text-decoration:underline;">October 8, 2019</span>

Idea: (I’ll explain later) Give a dense reward for being in a position above adversaries and penalize being below adversaries. A simple function might work, but we could also try something like what is shown here: [https://www.wolframalpha.com/input/?i=y%5E%281%2F3%29%2F%28x%5E4%2By%5E4%29%5E%281%2F2%29&assumption=%22%5E%22+-%3E+%22Real%22](https://www.wolframalpha.com/input/?i=y%5E%281%2F3%29%2F%28x%5E4%2By%5E4%29%5E%281%2F2%29&assumption=%22%5E%22+-%3E+%22Real%22)

One that will compute faster: [https://www.wolframalpha.com/input/?i=y%5E%281%2F3%29%2Fmax%28abs%28x%29%2Cabs%28y%29%29&assumption=%22%5E%22+-%3E+%22Real%22](https://www.wolframalpha.com/input/?i=y%5E%281%2F3%29%2Fmax%28abs%28x%29%2Cabs%28y%29%29&assumption=%22%5E%22+-%3E+%22Real%22)

**<span style="text-decoration:underline;">Assignment</span>**: Watch linear algebra, some basic Python and/or Openai Gym tutorials. You pick what you want and tell me about it. Write down questions as they come to you and I’ll try to answer them for you later.

Things to do next time we can sit at the computer together to work: [https://mikelyons.org/2018/05/25/Running-Retro-on-Google-Colab.html](https://mikelyons.org/2018/05/25/Running-Retro-on-Google-Colab.html) 

Also you can take notes here.

Like when you come up with questions. 

-It’s something I can explain later. The idea is that you get positive rewards in the regions above the enemies, and negative rewards in the regions below the enemies.



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Science-Project0.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Science-Project0.png "image_tooltip")


<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Science-Project1.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Science-Project1.png "image_tooltip")


So your balloon pilot will want to be in the white areas above enemies and avoid being in the red area below enemies.

Oooohhhh, the whiter it is the better reward

Yes

A simple function would be:



<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Science-Project2.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Science-Project2.png "image_tooltip")


But that doesn’t reward you for getting in close and popping their balloons.

Ooohhh

So, for example, your hypothesis might be about how good different reward functions are at training the neural net to play. Maybe one way will take longer than another to train it.

So like sparse r vs. dense r

Yes, and one “sparse” reward might be just game points, so only when you actually pop balloons. Then we can come up with a few possible dense rewards like the functions that give points just for being above or below, near or far from enemies. 

Or mabye just every frame your alive, 

Yes, but that might teach a game play style of always running away.

hhmmmm true, what if your sparse was whenever you acctually defeat an enemy, not just pop balloons, because remember, you have to bop them without with balloon to die

You can start a list of ideas for rewards to try.

Ok, just start a new doc and share it w/ you?

Sure.

Alright

[https://docs.google.com/document/d/1eixN-g98NlsuYQbrbwb9JfAhv8smtkW6qqrQDZj7xQE/edit](https://docs.google.com/document/d/1eixN-g98NlsuYQbrbwb9JfAhv8smtkW6qqrQDZj7xQE/edit)

<span style="text-decoration:underline;">October 10, 2019</span>

**<span style="text-decoration:underline;">Assignment:</span>** Work through some Colab notebooks from [https://colab.research.google.com/github/stared/thinking-in-tensors-writing-in-pytorch/](https://colab.research.google.com/github/stared/thinking-in-tensors-writing-in-pytorch/) \


Found a great online book: [http://immersivemath.com/ila/index.html](http://immersivemath.com/ila/index.html) You may be able to skim the parts you aren’t ready for, but it’s worth trying!

October 13:

Adding links: 

[https://github.com/hill-a/stable-baselines](https://github.com/hill-a/stable-baselines)

[https://towardsdatascience.com/stable-baselines-a-fork-of-openai-baselines-reinforcement-learning-made-easy-df87c4b2fc82?gi=e1b59e0a79a6](https://towardsdatascience.com/stable-baselines-a-fork-of-openai-baselines-reinforcement-learning-made-easy-df87c4b2fc82?gi=e1b59e0a79a6)


### <span style="text-decoration:underline;">October 14</span>

How to get your google drive files directly on your ubuntu linux system:

[https://linoxide.com/tools/how-use-google-drive-ubuntu-linux/](https://linoxide.com/tools/how-use-google-drive-ubuntu-linux/)

[https://github.com/astrada/google-drive-ocamlfuse](https://github.com/astrada/google-drive-ocamlfuse)


### <span style="text-decoration:underline;">October 16</span>

More resources: 

[https://www.youtube.com/user/schafer5/playlists](https://www.youtube.com/user/schafer5/playlists)

[https://jakevdp.github.io/PythonDataScienceHandbook/](https://jakevdp.github.io/PythonDataScienceHandbook/)


### <span style="text-decoration:underline;">October 18:</span>

Idea: think about how you would teach a person about balloon fight, and how you would teach them how to play. You wouldn’t just say: “here’s a controller, go beat level one.” You might do it in stages: “you want to flap and go higher,” then “you want to get on top of the bad guys and bump them,” then “you want to beat the whole level and move on.”

Can we teach the computer in stages? Will that be better than standard reinforcement by game score alone?


### <span style="text-decoration:underline;">October 22:</span>

Interesting article: [https://medium.com/@marksaroufim/can-deep-learning-solve-my-problem-a-type-theoretic-heuristic-e57f4d1658f](https://medium.com/@marksaroufim/can-deep-learning-solve-my-problem-a-type-theoretic-heuristic-e57f4d1658f)

Some links from that article:

[http://math.mit.edu/~dspivak/teaching/sp18/7Sketches.pdf](http://math.mit.edu/~dspivak/teaching/sp18/7Sketches.pdf)

[https://graphicallinearalgebra.net/](https://graphicallinearalgebra.net/)

[https://blog.jle.im/entry/purely-functional-typed-models-1.html](https://blog.jle.im/entry/purely-functional-typed-models-1.html)

[https://colah.github.io/posts/2015-09-NN-Types-FP/](https://colah.github.io/posts/2015-09-NN-Types-FP/)


### <span style="text-decoration:underline;">October 23:</span>

[https://github.com/vaibhawvipul/tildy-mdp](https://github.com/vaibhawvipul/tildy-mdp)

And the video referenced in the project: 

[https://www.youtube.com/watch?v=ggqnxyjaKe4](https://www.youtube.com/watch?v=ggqnxyjaKe4)


### <span style="text-decoration:underline;">October 25:</span>

[https://sites.google.com/view/deep-rl-bootcamp/lectures](https://sites.google.com/view/deep-rl-bootcamp/lectures)

[http://www0.cs.ucl.ac.uk/staff/d.silver/web/Teaching.html](http://www0.cs.ucl.ac.uk/staff/d.silver/web/Teaching.html)

[https://www.youtube.com/watch?v=2pWv7GOvuf0](https://www.youtube.com/watch?v=2pWv7GOvuf0)

[https://www.youtube.com/watch?v=oPGVsoBonLM](https://www.youtube.com/watch?v=oPGVsoBonLM)


### <span style="text-decoration:underline;">October 28:</span>

Since we got Andrej Karpathy’s pong ([http://karpathy.github.io/2016/05/31/rl/](http://karpathy.github.io/2016/05/31/rl/), [https://gist.github.com/karpathy/a4166c7fe253700972fcbc77e4ea32c5](https://gist.github.com/karpathy/a4166c7fe253700972fcbc77e4ea32c5)) working, I found these:

This one copies a lot of Karpathy’s method but tries to explain it more simply:

[https://medium.com/@dhruvp/how-to-write-a-neural-network-to-play-pong-from-scratch-956b57d4f6e0](https://medium.com/@dhruvp/how-to-write-a-neural-network-to-play-pong-from-scratch-956b57d4f6e0)

[https://github.com/dhruvp/atari-pong/blob/master/me_pong.py](https://github.com/dhruvp/atari-pong/blob/master/me_pong.py)

This one is an iPynb suitable for Jupyter or Colab, using pytorch. I have not tested it yet:

[http://deeplearningathome.com/](http://deeplearningathome.com/)

[https://gist.github.com/okuchaiev/d85179ec6315e5823db9895e583db937#file-pongfrompixels_in_pytorch-ipynb](https://gist.github.com/okuchaiev/d85179ec6315e5823db9895e583db937#file-pongfrompixels_in_pytorch-ipynb)

This one is also in pytorch, and I’m running it myself today:

[http://www.sagargv.com/blog/pong-ppo/](http://www.sagargv.com/blog/pong-ppo/)


### <span style="text-decoration:underline;">October 29, 2019:</span>

I was trying to figure out how to speed up the training with Cuda on the GPU, and I found that the Atari emulator is CPU-bound, same will be true for NES. There is this: 

[https://github.com/NVLABs/cule](https://github.com/NVLABs/cule)

For atari only, and it can speed up Atari in the GPU. I’ll look into it.


<!-- Docs to Markdown version 1.0β17 -->
