####InvestPhase.js JSLint Output (Problems)

1	Expected exactly one space between 'function' and '('.	(function() {

3	Missing 'use strict' statement.	var InvestPhase = function(config) {

3	Expected 'var' at column 5, not column 3.	var InvestPhase = function(config) {

3	Expected exactly one space between 'function' and '('.	var InvestPhase = function(config) {

5	Expected 'var' at column 13, not column 5.	var wallet = config.wallet;

6	Expected 'var' at column 13, not column 5.	var level = config.level;

6	Combine this with the previous 'var' statement.	var level = config.level;

8	Expected 'var' at column 13, not column 5.	var beginTime = 0;

8	Combine this with the previous 'var' statement.	var beginTime = 0;

9	Expected 'var' at column 13, not column 5.	var finished = false;

9	Combine this with the previous 'var' statement.	var finished = false;

10	Expected 'var' at column 13, not column 5.	var begin = false;

10	Combine this with the previous 'var' statement.	var begin = false;

11	Expected 'var' at column 13, not column 5.	var stockPrice = Math.random() * 300;

11	Combine this with the previous 'var' statement.	var stockPrice = Math.random() * 300;

12	Expected 'var' at column 13, not column 5.	var stockCount = 0;

12	Combine this with the previous 'var' statement.	var stockCount = 0;

14	Expected 'var' at column 13, not column 5.	var ip = {};

14	Combine this with the previous 'var' statement.	var ip = {};

16	Expected 'ip' at column 13, not column 5.	ip.getWallet = function () {

17	Expected 'return' at column 17, not column 7.	return wallet;

18	Expected '}' at column 13, not column 5.	}

18	Expected ';' and instead saw 'ip'.	}

20	Expected 'ip' at column 13, not column 5.	ip.getStockPrice = function () {

21	Expected 'return' at column 17, not column 7.	return stockPrice;

22	Expected '}' at column 13, not column 5.	}

22	Expected ';' and instead saw 'ip'.	}

24	Expected 'ip' at column 13, not column 5.	ip.getStockCount = function () {

25	Expected 'return' at column 17, not column 8.	return stockCount;

26	Expected '}' at column 13, not column 5.	}

26	Expected ';' and instead saw 'ip'.	}

28	Expected 'ip' at column 13, not column 5.	ip.addPoint = function() {

28	Expected exactly one space between 'function' and '('.	ip.addPoint = function() {

29	Expected 'var' at column 17, not column 7.	var delta = (Math.random() - 0.5) * 120;

30	Expected 'var' at column 17, not column 7.	var newPrice = Math.abs(stockPrice + delta);

30	Combine this with the previous 'var' statement.	var newPrice = Math.abs(stockPrice + delta);

32	Expected 'if' at column 17, not column 7.	if (newPrice > 1000) {

33	Expected 'newPrice' at column 21, not column 9.	newPrice = newPrice - 2 * delta;

34	Expected '}' at column 17, not column 7.	};

34	Missing space between '}' and ';'.	};

34	Unexpected ';'.	};

35	Expected 'return' at column 17, not column 7.	return stockPrice = Math.round(newPrice, 2);

35	Expected ';' and instead saw '='.	return stockPrice = Math.round(newPrice, 2);

35	Unreachable '=' after 'return'.	return stockPrice = Math.round(newPrice, 2);

35	Expected '=' at column 17, not column 25.	return stockPrice = Math.round(newPrice, 2);

35	Expected an identifier and instead saw '='.	return stockPrice = Math.round(newPrice, 2);

35	Stopping. (44% scanned).	return stockPrice = Math.round(newPrice, 2);

----------------------------------------------------------------------------------------------------------------

####HuntPhase.js JSLint Output (Problems)

1	Expected exactly one space between 'function' and '('.	(function() {

3	Missing 'use strict' statement.	var HuntPhase = function(config) {

3	Expected 'var' at column 5, not column 3.	var HuntPhase = function(config) {

3	Expected exactly one space between 'function' and '('.	var HuntPhase = function(config) {

5	Expected 'var' at column 13, not column 5.	var wallet = config.wallet;

6	Expected 'var' at column 13, not column 5.	var level = config.level;

6	Combine this with the previous 'var' statement.	var level = config.level;

8	Expected 'var' at column 13, not column 5.	var opportunityToNext = 100;

8	Combine this with the previous 'var' statement.	var opportunityToNext = 100;

9	Expected 'var' at column 13, not column 5.	var finished = false;

9	Combine this with the previous 'var' statement.	var finished = false;

10	Expected 'var' at column 13, not column 5.	var begin = false;

10	Combine this with the previous 'var' statement.	var begin = false;

11	Expected 'var' at column 13, not column 5.	var currentWord = null;

11	Combine this with the previous 'var' statement.	var currentWord = null;

12	Expected 'var' at column 13, not column 5.	var dictionary = [

12	Combine this with the previous 'var' statement.	var dictionary = [

13	Expected '{' at column 21, not column 7.	{

14	Expected 'word' at column 25, not column 9.	word: "att",

15	Expected 'score' at column 25, not column 9.	score: 10

16	Expected '}' at column 21, not column 7.	},

17	Expected '{' at column 21, not column 7.	{

18	Expected 'word' at column 25, not column 9.	word: "verizon",

19	Expected 'score' at column 25, not column 9.	score: 20

20	Expected '}' at column 21, not column 7.	},

21	Expected '{' at column 21, not column 7.	{

22	Expected 'word' at column 25, not column 9.	word: "apple",

23	Expected 'score' at column 25, not column 9.	score: 10

24	Expected '}' at column 21, not column 7.	},

25	Expected '{' at column 21, not column 7.	{

26	Expected 'word' at column 25, not column 9.	word: "amazon",

27	Expected 'score' at column 25, not column 9.	score: 10

28	Expected '}' at column 21, not column 7.	},

29	Expected '{' at column 21, not column 7.	{

30	Expected 'word' at column 25, not column 9.	word: "microsoft",

31	Expected 'score' at column 25, not column 9.	score: 20

32	Expected '}' at column 21, not column 7.	},

33	Expected '{' at column 21, not column 7.	{

34	Expected 'word' at column 25, not column 9.	word: "alphabet",

35	Expected 'score' at column 25, not column 9.	score: 20

36	Expected '}' at column 21, not column 7.	},

37	Expected '{' at column 21, not column 7.	{

38	Expected 'word' at column 25, not column 9.	word: "twitter",

39	Expected 'score' at column 25, not column 9.	score: 15

40	Expected '}' at column 21, not column 7.	},

41	Expected '{' at column 21, not column 7.	{

42	Expected 'word' at column 25, not column 9.	word: "comcast",

43	Expected 'score' at column 25, not column 9.	score: 10

44	Expected '}' at column 21, not column 7.	}

45	Expected ']' at column 17, not column 5.	];

45	Too many errors. (49% scanned).	];

----------------------------------------------------------------------------------------------------------------

All of these issues have been resolved; by this I mean that we learned in class that no matter what most static analyzers will still find issue with your code, even after you have fixed them. So we fixed all the fixable issues.


