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

`for player in all_players:`
    `if player.lock:`
        `varables.append(solver.IntVar(1,1,player.name))`
    `elif player.ban:`
        `varables.append(solver.IntVar(0,0,player.name))`
    `else:`
        `varables.append(solver.IntVar(0,1,player.name))`

## Objective function

`for i, player in enumerate(all_players):`
    `objective.SetCoefficient(variables[i], player.projected)`
