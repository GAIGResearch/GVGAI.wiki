The 2 player version of the sample RHEA controller implements an online (rolling horizon) evolutionary algorithm to decide the next move to make. At every game step, a (new) small population of individuals is evolved during the 40 ms given. Each individual represents a sequence of actions, and its fitness is calculated with a heuristic that evaluates the state reached after applying all these actions. The move returned is the first action of the best individual found.
 
The complete code for this agent is contained in a single class: [Agent.java](https://github.com/EssexUniversityMCTS/gvgai/blob/master/src/tracks/multiPlayer/advanced/sampleRHEA/Agent.java) (although it uses a heuristic class, also in the framework: [WinScoreHuristic.java](https://github.com/EssexUniversityMCTS/gvgai/blob/master/src/tracks/multiPlayer/tools/heuristics/WinScoreHeuristic.java)). Here, we highlight some interesting parts of this agent.

First, the function that evaluates an individual, from [Agent.java](https://github.com/EssexUniversityMCTS/gvgai/blob/master/src/tracks/multiPlayer/advanced/sampleRHEA/Agent.java). Note that an array of actions must be supplied to the advance function. The opponent model is random:
```
private double evaluate(Individual individual, StateHeuristicMulti heuristic, StateObservationMulti state) {

        ElapsedCpuTimer elapsedTimerIterationEval = new ElapsedCpuTimer();

        StateObservationMulti st = state.copy();
        int i;
        for (i = 0; i < SIMULATION_DEPTH; i++) {
            double acum = 0, avg;
            if (! st.isGameOver()) {
                ElapsedCpuTimer elapsedTimerIteration = new ElapsedCpuTimer();

                // Multi player advance method
                Types.ACTIONS[] advanceActs = new Types.ACTIONS[noPlayers];
                for (int k = 0; k < noPlayers; k++) {
                    if (k == playerID)
                        advanceActs[k] = action_mapping[k].get(individual.actions[i]);
                    else advanceActs[k] = action_mapping[k].get(randomGenerator.nextInt(N_ACTIONS[k]));
                }
                st.advance(advanceActs);

                acum += elapsedTimerIteration.elapsedMillis();
                avg = acum / (i+1);
                remaining = timer.remainingTimeMillis();
                if (remaining < 2*avg || remaining < BREAK_MS) break;
            } else {
                break;
            }
        }

        StateObservationMulti first = st.copy();
        double value = heuristic.evaluateState(first, playerID);

        // Apply discount factor
        value *= Math.pow(DISCOUNT,i);

        individual.value = value;

        numEvals++;
        acumTimeTakenEval += (elapsedTimerIterationEval.elapsedMillis());
        avgTimeTakenEval = acumTimeTakenEval / numEvals;
        remaining = timer.remainingTimeMillis();

        return value;
    }
```
Here is the code of the heuristic that evaluates a given state, used at the end of the function described above, from [WinScoreHuristic.java](https://github.com/EssexUniversityMCTS/gvgai/blob/master/src/tracks/multiPlayer/tools/heuristics/WinScoreHeuristic.java). If the game was won or lost, it returns a huge positive (resp. negative) number as fitness. Otherwise, it returns the score of the game at that state.
```
public class WinScoreHeuristic extends StateHeuristicMulti {

    private static final double HUGE_NEGATIVE = -1000.0;
    private static final double HUGE_POSITIVE =  1000.0;

    public WinScoreHeuristic(StateObservationMulti stateObs) {}

    public double evaluateState(StateObservationMulti stateObs, int playerID) {
        boolean gameOver = stateObs.isGameOver();
        Types.WINNER win = stateObs.getMultiGameWinner()[playerID];
        Types.WINNER oppWin = stateObs.getMultiGameWinner()[(playerID + 1) % stateObs.getNoPlayers()];
        double rawScore = stateObs.getGameScore(playerID);

        if(gameOver && (win == Types.WINNER.PLAYER_LOSES || oppWin == Types.WINNER.PLAYER_WINS))
            return HUGE_NEGATIVE;

        if(gameOver && (win == Types.WINNER.PLAYER_WINS || oppWin == Types.WINNER.PLAYER_LOSES))
            return HUGE_POSITIVE;

        return rawScore;
    }
}
```
There are several customizable parameters:
* Population size
* Individual length
* Discount factor
* Crossover type (uniform or 1-point crossover)
* Reevaluation of previous individuals
* Number of genes mutated
* Tournament size
* Elitism