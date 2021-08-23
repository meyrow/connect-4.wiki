I would like to share my experience in the this project (forward master degree in Data Minning)
The code is stored in github https://github.com/meyrow/connect-4

The game Connect-4 seems not to be than complex, there are a many web sites claiming how easy it is to win in this game. They guarantee a victory in the game if you apply some techniques. Search on the internet "how to win connect 4 easily", and you will be impressed how easy it is to win. But it is incorrect.
According to science article [Infinite Connect-Four Is Solved: Draw](https://link.springer.com/chapter/10.1007/978-3-642-31866-5_18) it is proved that if both players are experts the outcome of the play would be draws.

[For classic Connect Four played on 6 high, 7 wide grid, there are 4,531,985,219,092 positions for all game boards populated with 0 to 42 pieces](https://en.wikipedia.org/wiki/Connect_Four)

This empirical project will strength the proof of the article.
A deep neural network traning process learn how to improve its model. The winner model will be challenge by a new model. If the new model is taken to be better than the previous, then the new model will lead for next game. This routine will go on until we have two models who are invincible. The two models plays against each other, called self-play, expecting that all the games will result with draws/

A second indication that our models are improved by the time of iterations, is meseaured by validation loss and policy loss. If the loss (error) is improved by each iteration then Neural Network is learning properly without overfitting. 

![Self-play in connect-4](https://user-images.githubusercontent.com/45011444/130492136-2c25b8ea-7dee-4360-b7fc-a9f16cca370f.png)

![Self-play in connect-4. By the time win less](https://user-images.githubusercontent.com/45011444/130493395-c69527f4-3040-4143-a20f-fc607cf864d7.png)