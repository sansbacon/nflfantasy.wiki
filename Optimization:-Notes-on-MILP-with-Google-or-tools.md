## Initialization

`solver = pywrap.lp.Solver(name, CBC_MIXED . . . )`

It is mixed integer programming because some values can only be integers (such as 0,1 for whether player is on the team or 1 required QB) and others can be decimals (such as the team's expected fantasy points)

## Player container

`all_players = []`

Flexible way to read in projections file

## Variables container

`variables = []`

These are the optimizer variables

## Loop through players

```
for player in all_players:
    if player.lock:
        varables.append(solver.IntVar(1,1,player.name))
    elif player.ban:
        varables.append(solver.IntVar(0,0,player.name))
    else:
        varables.append(solver.IntVar(0,1,player.name))
```
## Objective function

This will sum the team points. If the player is chosen, the value is 1 * projection.
If the player is not chosen, it is 0 * projection.

```
for i, player in enumerate(all_players):
    objective.SetCoefficient(variables[i], player.projected)
```

## Salary cap constraint

This will sum the team salary. If the player is chosen, the value of variables[i] is 1, so the constraint is 1 * salary.
If the player is not chosen, variables[i] is 0, so it is 0 * salary.

```
salary_cap = solver.Constraint(0, SALARY_CAP)

for i, player in enumerate(all_players);
    salary_cap.setCoefficient(variables[i], player.salary)
```

## Size cap constraint

Unclear exactly how this works

```
size_cap = solver.Constraint(ROSTER_SIZE, ROSTER_SIZE)

for variable in variables:
    size_cap.setCoefficient(variable, 1)
```

## Sources to review

Becker & Sun, An analytical approach for fantasy football draft and lineup management, J Quant Anal Sports 2016:12(1): 17-30.

Belien et al., Optimization modeling for analyzing fantasy sport games.

Fry, Lundberg, Ohlmann (2007) Stochastic dynamic programming model

Fry et al., Player Selection Heuristic

Gibson, Desai, and Zhao, An Automated Technique for Drafting Territories in the Board Game Risk, Proceedings of the Sixth AAAI Conference on Artificial Intelligence.

Hunter, Vielma, and Zaman, Picking Winners Using Integer Programming

Matthews et al., Competing With Humans at Fantasy Football, Proceedings of the Twenty-Sixth AAAI Conference on Artificial Intelligence. 

Newell, Optimizing daily fantasy sports contests through stochastic integer programming, M.S. Thesis, KSU (2017).

Steinberg, How daily fantasy football pricing algorithms work, dailyfantasywinners.com