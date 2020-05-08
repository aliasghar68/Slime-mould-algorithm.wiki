In this paper, a new stochastic optimizer, which is called slime mould algorithm (SMA), is proposed based upon the oscillation mode of slime mould in nature. The proposed SMA has several new features with a unique mathematical model that uses adaptive weights to simulate the process of producing positive and negative feedback of the propagation wave of slime mould based on bio-oscillator to form the optimal path for connecting food with excellent exploratory ability and exploitation propensity. The proposed SMA is compared with up-to-date metaheuristics in an extensive set of benchmarks to verify the efficiency. Moreover, four classical engineering structure problems are utilized to estimate the efficacy of the algorithm in optimizing engineering problems. The results demonstrate that the proposed SMA algorithm benefits from competitive, often outstanding performance on different search landscapes. Source codes of SMA are publicly available at http://www.alimirjalili.com/SMA.html

Brief description of SMA
1 Approach food
To model the approaching behavior of slime mould as a mathematical equation, the following rule is proposed to imitate the contraction mode:
(X(t+1) ) ⃗={█((X_b (t) ) ⃗+(vb) ⃗∙(W ⃗∙(X_A (t) ) ⃗-(X_B (t) ) ⃗ ),r<p@(vc) ⃗∙(X(t) ) ⃗,r≥p)┤
(1)
where( vb) ⃗  is a parameter with a range of [-a,a], (vc) ⃗ decreases linearly from one to zero.  t represents the current iteration,( X_b ) ⃗  represents the individual location with the highest odor concentration currently found, X ⃗  represents the location of slime mould, (X_A ) ⃗ and (X_B ) ⃗ represent two individuals randomly selected from the swarm, W ⃗ represents the weight of slime mould.
The formula of p is as follows:
p=tanh⁡|S(i)-DF|	(2)
where i∈1,2,…,n, S(i) represents the fitness of X ⃗, DF represents the best fitness obtained in all iterations.
The formula of (vb) ⃗  is as follows:
(vb) ⃗=[-a,a]	  (3)
a=arctanh⁡(-(t/(max⁡_t))+1)	  (4)
The formula of W ⃗ is listed as follows:  
(W(SmellIndex(i))) ⃗={█(1+r∙log⁡((bF-S(i))/(bF-wF)+1),condition  @1-r∙log⁡((bF-S(i))/(bF-wF)+1),&others)┤
  (5)
SmellIndex=sort(S)	  (6)
where condition indicates that S(i) ranks first half of the population，r denotes the random value in the interval of [0,1]，bF denotes the optimal fitness obtained in the current iterative process, wF denotes the worst fitness value obtained in the iterative process currently, SmellIndex denotes the sequence of fitness values sorted(ascends in the minimum value problem).
2 Wrap food
The mathematical formula for updating the location of slime mould is as follows:
(X^* ) ⃗={█(rand∙(UB-LB)+LB,rand<z              @(X_b (t) ) ⃗+(vb) ⃗∙(W∙(X_A (t) ) ⃗-(X_B (t) ) ⃗ ),r<p          @(vc) ⃗∙(X(t) ) ⃗,r≥p                                                         )┤	   (7)
where LB and UB denote the lower and upper boundaries of the search range, rand and r denote the random value in [0,1]. 
3 Grabble food
The value of (vb) ⃗  oscillates randomly between [-a,a] and gradually approaches zero as the iterations increase. The value of (vc) ⃗ oscillates between [-1,1] and tends to zero eventually. 

Algorithm 1 Pseudo-code of SMA
Initialize the parameters popsize, Max_iteraition;
Initialize the positions of slime mould X_i (i=1,2,…,n);
While (t≤Max_iteraition)
Calculate the fitness of all slime mould;
         Update bestFitness,〖 X〗_b
Calculate the W by Eq. (5);
For each search portion
    Update p,vb,vc;
    Update positions by Eq.(7);
End For
t=t+1;
End While
Return 〖bestFitness,X〗_b;


Reference

[1] Shimin Li, Huiling Chen, Mingjing Wang, Ali Asghar Heidari, Seyedali Mirjalili, Slime mould algorithm: A new method for stochastic optimization, Future Generation Computer Systems, 2020.
DOI: https://doi.org/10.1016/j.future.2020.03.055


