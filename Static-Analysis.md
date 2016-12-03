####InvestPhase.js JSLint Output (Problems)

7	Combine this with the previous 'var' statement.	var level = config.level;

9	Combine this with the previous 'var' statement.	var opportunityToNext = 100;

10	Combine this with the previous 'var' statement.	var dead = false;

11	Combine this with the previous 'var' statement.	var begin = false;

12	Combine this with the previous 'var' statement.	var advance = false;

13	Combine this with the previous 'var' statement.	var dictionary = [

47	Combine this with the previous 'var' statement.	var currentWord = dictionary[0];

49	Combine this with the previous 'var' statement.	var ip = {};

106	'module' was used before it was defined.	module.exports = HuntPhase;

----------------------------------------------------------------------------------------------------------------

####HuntPhase.js JSLint Output (Problems)

Combine this with the previous 'var' statement.	var beginTime = 0;

9	Combine this with the previous 'var' statement.	var finished = false;

10	Combine this with the previous 'var' statement.	var begin = false;

11	Combine this with the previous 'var' statement.	var stockPrice = Math.random() * 300;

12	Combine this with the previous 'var' statement.	var stockCount = 0;

14	Combine this with the previous 'var' statement.	var ip = {};

34	Combine this with the previous 'var' statement.	var newPrice = Math.abs(stockPrice + delta);

83	'module' was used before it was defined.	module.exports = InvestPhase;



As with any LINTer there are always issues which one may choose to ignore, for the sake of following a specific convention within our chosen style guide. JSLINT complains about our use of multiple var statements, where they could be combined into one. However the node.js style guide we follow (https://github.com/felixge/node-style-guide) says to not use a single var. 
***





