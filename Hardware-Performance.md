![VSX Board](http://nearist.ai/wp-content/uploads/2018/04/VSX_Board_Square_Face_500x221.jpg)

**Storage**
Each VSX card has 42 GB of storage for holding reference vectors.

**Processing**
Each VSX card searches its memory at a rate of 20 ms / GB. 

This leads to a very simple equation for calculating the expected latency for a single vector:
![Latency Equation](http://nearist.ai/wp-content/uploads/2018/04/Latency_Equation.png)

Datasets are always distributed evenly across all available VSX cards.



