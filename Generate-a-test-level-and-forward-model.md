GameDescription class allows level generator to test their levels. It transforms an input string of characters to a level and support you with a [State Observation and Forward Model](https://github.com/EssexUniversityMCTS/gvgai/wiki/Forward-Model-and-State-Observation). The input characters should be the registered in the game level mapping, otherwise you need to supply your own level mapping hashmap (for easy constructing your hashmap check [LevelMapping](https://github.com/EssexUniversityMCTS/gvgai/wiki/Level-Mapping-Class) class). The following table describes these functions in details:

<table>
<thead>
<tr align="center">
<td><b>GameDescription functions</b></td>
<td><b>Description</b></td>
</tr> 
</thead>

<tbody>
<tr>
<td>StateObservation testLevel(String level)</td>
<td rowspan="2">This function takes a level string and transform it using either the main level mapping hashmap or the supplied hashmap to construct a StateObservation object. The StateObservation object can be used to simulate the level and evaluate it.</td>
</tr>
<tr>
<td>StateObservation testLevel(String level, HashMap\<Character, ArrayList\<String>> charMapping)</td>
</tr>
</tbody>
</table>