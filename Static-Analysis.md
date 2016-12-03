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
---------------------------------------------------------------------------------
All Static Analyzer Output:

InvestPhase.js JSLint Output (Problems)

1 Expected exactly one space between 'function' and '('. (function() {

3 Missing 'use strict' statement. var InvestPhase = function(config) {

3 Expected 'var' at column 5, not column 3. var InvestPhase = function(config) {

3 Expected exactly one space between 'function' and '('. var InvestPhase = function(config) {

5 Expected 'var' at column 13, not column 5. var wallet = config.wallet;

6 Expected 'var' at column 13, not column 5. var level = config.level;

6 Combine this with the previous 'var' statement. var level = config.level;

8 Expected 'var' at column 13, not column 5. var beginTime = 0;

8 Combine this with the previous 'var' statement. var beginTime = 0;

9 Expected 'var' at column 13, not column 5. var finished = false;

9 Combine this with the previous 'var' statement. var finished = false;

10 Expected 'var' at column 13, not column 5. var begin = false;

10 Combine this with the previous 'var' statement. var begin = false;

11 Expected 'var' at column 13, not column 5. var stockPrice = Math.random() * 300;

11 Combine this with the previous 'var' statement. var stockPrice = Math.random() * 300;

12 Expected 'var' at column 13, not column 5. var stockCount = 0;

12 Combine this with the previous 'var' statement. var stockCount = 0;

14 Expected 'var' at column 13, not column 5. var ip = {};

14 Combine this with the previous 'var' statement. var ip = {};

16 Expected 'ip' at column 13, not column 5. ip.getWallet = function () {

17 Expected 'return' at column 17, not column 7. return wallet;

18 Expected '}' at column 13, not column 5. }

18 Expected ';' and instead saw 'ip'. }

20 Expected 'ip' at column 13, not column 5. ip.getStockPrice = function () {

21 Expected 'return' at column 17, not column 7. return stockPrice;

22 Expected '}' at column 13, not column 5. }

22 Expected ';' and instead saw 'ip'. }

24 Expected 'ip' at column 13, not column 5. ip.getStockCount = function () {

25 Expected 'return' at column 17, not column 8. return stockCount;

26 Expected '}' at column 13, not column 5. }

26 Expected ';' and instead saw 'ip'. }

28 Expected 'ip' at column 13, not column 5. ip.addPoint = function() {

28 Expected exactly one space between 'function' and '('. ip.addPoint = function() {

29 Expected 'var' at column 17, not column 7. var delta = (Math.random() - 0.5) * 120;

30 Expected 'var' at column 17, not column 7. var newPrice = Math.abs(stockPrice + delta);

30 Combine this with the previous 'var' statement. var newPrice = Math.abs(stockPrice + delta);

32 Expected 'if' at column 17, not column 7. if (newPrice > 1000) {

33 Expected 'newPrice' at column 21, not column 9. newPrice = newPrice - 2 * delta;

34 Expected '}' at column 17, not column 7. };

34 Missing space between '}' and ';'. };

34 Unexpected ';'. };

35 Expected 'return' at column 17, not column 7. return stockPrice = Math.round(newPrice, 2);

35 Expected ';' and instead saw '='. return stockPrice = Math.round(newPrice, 2);

35 Unreachable '=' after 'return'. return stockPrice = Math.round(newPrice, 2);

35 Expected '=' at column 17, not column 25. return stockPrice = Math.round(newPrice, 2);

35 Expected an identifier and instead saw '='. return stockPrice = Math.round(newPrice, 2);

35 Stopping. (44% scanned). return stockPrice = Math.round(newPrice, 2);

HuntPhase.js JSLint Output (Problems)

1 Expected exactly one space between 'function' and '('. (function() {

3 Missing 'use strict' statement. var HuntPhase = function(config) {

3 Expected 'var' at column 5, not column 3. var HuntPhase = function(config) {

3 Expected exactly one space between 'function' and '('. var HuntPhase = function(config) {

5 Expected 'var' at column 13, not column 5. var wallet = config.wallet;

6 Expected 'var' at column 13, not column 5. var level = config.level;

6 Combine this with the previous 'var' statement. var level = config.level;

8 Expected 'var' at column 13, not column 5. var opportunityToNext = 100;

8 Combine this with the previous 'var' statement. var opportunityToNext = 100;

9 Expected 'var' at column 13, not column 5. var finished = false;

9 Combine this with the previous 'var' statement. var finished = false;

10 Expected 'var' at column 13, not column 5. var begin = false;

10 Combine this with the previous 'var' statement. var begin = false;

11 Expected 'var' at column 13, not column 5. var currentWord = null;

11 Combine this with the previous 'var' statement. var currentWord = null;

12 Expected 'var' at column 13, not column 5. var dictionary = [

12 Combine this with the previous 'var' statement. var dictionary = [

13 Expected '{' at column 21, not column 7. {

14 Expected 'word' at column 25, not column 9. word: "att",

15 Expected 'score' at column 25, not column 9. score: 10

16 Expected '}' at column 21, not column 7. },

17 Expected '{' at column 21, not column 7. {

18 Expected 'word' at column 25, not column 9. word: "verizon",

19 Expected 'score' at column 25, not column 9. score: 20

20 Expected '}' at column 21, not column 7. },

21 Expected '{' at column 21, not column 7. {

22 Expected 'word' at column 25, not column 9. word: "apple",

23 Expected 'score' at column 25, not column 9. score: 10

24 Expected '}' at column 21, not column 7. },

25 Expected '{' at column 21, not column 7. {

26 Expected 'word' at column 25, not column 9. word: "amazon",

27 Expected 'score' at column 25, not column 9. score: 10

28 Expected '}' at column 21, not column 7. },

29 Expected '{' at column 21, not column 7. {

30 Expected 'word' at column 25, not column 9. word: "microsoft",

31 Expected 'score' at column 25, not column 9. score: 20

32 Expected '}' at column 21, not column 7. },

33 Expected '{' at column 21, not column 7. {

34 Expected 'word' at column 25, not column 9. word: "alphabet",

35 Expected 'score' at column 25, not column 9. score: 20

36 Expected '}' at column 21, not column 7. },

37 Expected '{' at column 21, not column 7. {

38 Expected 'word' at column 25, not column 9. word: "twitter",

39 Expected 'score' at column 25, not column 9. score: 15

40 Expected '}' at column 21, not column 7. },

41 Expected '{' at column 21, not column 7. {

42 Expected 'word' at column 25, not column 9. word: "comcast",

43 Expected 'score' at column 25, not column 9. score: 10

44 Expected '}' at column 21, not column 7. }

45 Expected ']' at column 17, not column 5. ];

45 Too many errors. (49% scanned). ];

invest.component.js

2 Expected 'use strict' at column 5, not column 3. 'use strict';

4 Expected 'function' at column 5, not column 3. function InvestPartController($scope, $interval, $timeout, socket) {

6 Expected 'var' at column 9, not column 5. var ctrl = this;

8 Expected '$scope' at column 9, not column 5. $scope.player = ctrl.player;

9 Expected '$scope' at column 9, not column 5. $scope.walletTemp = ctrl.player.wallet;

10 Expected '$scope' at column 9, not column 5. $scope.stockCount = 0;

11 Expected '$scope' at column 9, not column 5. $scope.currentPrice = null;

12 Expected '$scope' at column 9, not column 5. $scope.stockPrice = [];

13 Expected '$scope' at column 9, not column 5. $scope.started = false;

14 Expected '$scope' at column 9, not column 5. $scope.finished = false;

15 Expected '$scope' at column 9, not column 5. $scope.totalBuy = 0;

16 Expected '$scope' at column 9, not column 5. $scope.buyCount = 0;

17 Expected '$scope' at column 9, not column 5. $scope.averageBuy = 0;

19 Expected '$scope' at column 9, not column 5. $scope.chartConfig = {

20 Expected 'options' at column 13, not column 7. options: {

21 Expected 'chart' at column 17, not column 9. chart: {

22 Expected 'type' at column 21, not column 11. type: 'line',

23 Expected 'animation' at column 21, not column 11. animation: Highcharts.svg,

23 'Highcharts' was used before it was defined. animation: Highcharts.svg,

24 Expected 'backgroundColor' at column 21, not column 11. backgroundColor: "#fde6b7"

25 Expected '}' at column 17, not column 9. },

26 Expected 'legend' at column 17, not column 9. legend: {

27 Expected 'enabled' at column 21, not column 11. enabled: false

28 Expected '}' at column 17, not column 9. }

29 Expected '}' at column 13, not column 7. },

30 Expected 'series' at column 13, not column 7. series: [{

31 Expected 'data' at column 17, not column 9. data: $scope.stockPrice

32 Expected '}' at column 13, not column 7. }],

33 Expected 'title' at column 13, not column 7. title: {

34 Expected 'text' at column 17, not column 9. text: 'Company X' // TODO: fetch company names?

35 Expected '}' at column 13, not column 7. },

36 Expected 'xAxis' at column 13, not column 7. xAxis: {

37 Expected 'currentMin' at column 17, not column 9. currentMin: 0,

38 Expected 'currentMax' at column 17, not column 9. currentMax: 300,

39 Expected 'title' at column 17, not column 9. title: {text: 'Days'}

40 Expected '}' at column 13, not column 7. },

41 Expected 'yAxis' at column 13, not column 7. yAxis: {

42 Expected 'currentMin' at column 17, not column 9. currentMin: 0,

43 Expected 'currentMax' at column 17, not column 9. currentMax: 1000,

44 Expected 'title' at column 17, not column 9. title: {text: 'Stock Price ($)'}

45 Expected '}' at column 13, not column 7. },

46 Expected 'loading' at column 13, not column 7. loading: false

47 Expected '}' at column 9, not column 5. };

49 Expected '$scope' at column 9, not column 5. $scope.startInvest = function () {

50 Expected 'socket' at column 13, not column 7. socket.emit('startInvest', {level: 1});

51 Expected '}' at column 9, not column 5. };

52 Expected 'socket' at column 9, not column 5. socket.on('begin', function(resp){

52 Expected exactly one space between 'function' and '('. socket.on('begin', function(resp){

52 Expected exactly one space between ')' and '{'. socket.on('begin', function(resp){

52 Missing space between ')' and '{'. socket.on('begin', function(resp){

52 Too many errors. (40% scanned). socket.on('begin', function(resp){

hunt.component.js

2 Expected 'use strict' at column 5, not column 3. 'use strict';

4 Expected 'function' at column 5, not column 3. function HuntPartController($scope, $interval, $timeout) {

6 Expected 'var' at column 9, not column 5. var ctrl = this

6 Expected ';' and instead saw 'this'. var ctrl = this

9 Expected 'this' at column 9, not column 5. this.beginHunt = function () {}

9 Expected ';' and instead saw 'this'. this.beginHunt = function () {}

10 Expected 'this' at column 9, not column 5. this.fetchDictionary = function () {}

10 Expected ';' and instead saw 'this'. this.fetchDictionary = function () {}

12 Expected 'this' at column 9, not column 5. this.finishHunt = function () {}

12 Expected ';' and instead saw '}'. this.finishHunt = function () {}

14 Expected '}' at column 5, not column 1. };

14 Missing space between '}' and ';'. };

14 Unexpected ';'. };

16 Expected 'angular' at column 5, not column 3. angular.module('myApp').component('hunt', {

17 Expected 'templateUrl' at column 9, not column 5. templateUrl: 'hunt.html',

18 Expected 'controller' at column 9, not column 5. controller: HuntPartController,

19 Expected 'bindings' at column 9, not column 5. bindings: {

20 Expected 'player' at column 13, not column 7. player: '='

21 Expected '}' at column 9, not column 5. }

22 Expected '}' at column 5, not column 3. });

24 Move the invocation into the parens that contain the function. })(window.angular);

24 Unexpected '(space)'. })(window.angular);

game.controller.js

1 Expected exactly one space between 'function' and '('. (function() {

2 Missing 'use strict' statement. var InvestPhase = require('./InvestPhase');

2 Expected 'var' at column 5, not column 3. var InvestPhase = require('./InvestPhase');

2 'require' was used before it was defined. var InvestPhase = require('./InvestPhase');

4 Expected 'var' at column 5, not column 3. var GameController = function(config) {

4 Combine this with the previous 'var' statement. var GameController = function(config) {

4 Expected exactly one space between 'function' and '('. var GameController = function(config) {

4 Unexpected '(space)'. var GameController = function(config) {

6 Expected 'var' at column 13, not column 5. var id = config.id || '';

7 Expected 'var' at column 13, not column 5. var name = config.name || 'Player';

7 Combine this with the previous 'var' statement. var name = config.name || 'Player';

9 Expected 'var' at column 13, not column 5. var score = 0;

9 Combine this with the previous 'var' statement. var score = 0;

10 Expected 'var' at column 13, not column 5. var level = 1;

10 Combine this with the previous 'var' statement. var level = 1;

11 Expected 'var' at column 13, not column 5. var wallet = 5000;

11 Combine this with the previous 'var' statement. var wallet = 5000;

12 Expected 'var' at column 13, not column 5. var phase = null;

12 Combine this with the previous 'var' statement. var phase = null;

13 Expected 'var' at column 13, not column 5. var isDead = 0;

13 Combine this with the previous 'var' statement. var isDead = 0;

15 Expected 'var' at column 13, not column 5. var gc = { };

15 Combine this with the previous 'var' statement. var gc = { };

18 Expected 'gc' at column 13, not column 5. gc.getId = function() {

18 Expected exactly one space between 'function' and '('. gc.getId = function() {

19 Expected 'return' at column 17, not column 7. return id;

20 Expected '}' at column 13, not column 5. };

22 Expected 'gc' at column 13, not column 5. gc.getWallet = function() {

22 Expected exactly one space between 'function' and '('. gc.getWallet = function() {

23 Expected 'return' at column 17, not column 7. return wallet;

24 Expected '}' at column 13, not column 5. };

26 Expected 'gc' at column 13, not column 5. gc.setWallet = function(value) {

26 Expected exactly one space between 'function' and '('. gc.setWallet = function(value) {

27 Expected 'return' at column 17, not column 7. return wallet = value;

27 Expected ';' and instead saw '='. return wallet = value;

27 Unreachable '=' after 'return'. return wallet = value;

27 Expected '=' at column 17, not column 21. return wallet = value;

27 Expected an identifier and instead saw '='. return wallet = value;

27 Stopping. (37% scanned). return wallet = value;

io.js

1 'module' was used before it was defined. module.exports =

1 Unexpected '(space)'. module.exports =

2 Expected '(' at column 5, not column 1. (function(app, io) {

2 Expected exactly one space between 'function' and '('. (function(app, io) {

3 Missing 'use strict' statement. var util = require('util');

3 Expected 'var' at column 9, not column 3. var util = require('util');

3 'require' was used before it was defined. var util = require('util');

4 Expected 'var' at column 9, not column 3. var GameController = require('./../models/GameController');

4 Combine this with the previous 'var' statement. var GameController = require('./../models/GameController');

6 Expected 'g' at column 9, not column 3. g = {

6 'g' was used before it was defined. g = {

7 Expected 'io' at column 13, not column 5. io: undefined,

8 Expected 'games' at column 13, not column 5. games: []

9 Expected '}' at column 9, not column 3. };

11 Expected 'function' at column 9, not column 3. function init(sio) {

12 Expected 'g' at column 13, not column 5. g.io = sio;

13 Expected 'bindSocketEvents' at column 13, not column 5. bindSocketEvents();

13 'bindSocketEvents' was used before it was defined. bindSocketEvents();

15 Expected 'return' at column 13, not column 5. return g;

16 Expected '}' at column 9, not column 3. };

16 Missing space between '}' and ';'. };

16 Unexpected ';'. };

18 Expected 'function' at column 9, not column 3. function bindSocketEvents() {

19 Expected 'g' at column 13, not column 5. g.io.sockets.on('connection', function onConnection(socket) {

20 Expected 'util' at column 17, not column 7. util.log("Client has connected: " + socket.id);

22 Expected 'socket' at column 17, not column 7. socket.emit('connected', { id: socket.id });

24 Expected 'var' at column 17, not column 7. var game = new GameController({ id: socket.id });

25 Expected 'g' at column 17, not column 7. g.games.push(game);

28 Expected 'socket' at column 17, not column 7. socket.on('buyStock', onBuyStock);

28 'onBuyStock' was used before it was defined. socket.on('buyStock', onBuyStock);

29 Expected 'socket' at column 17, not column 7. socket.on('sellStock', onSellStock);

29 'onSellStock' was used before it was defined. socket.on('sellStock', onSellStock);

30 Expected 'socket' at column 17, not column 7. socket.on('startInvest', onStartInvest);

30 'onStartInvest' was used before it was defined. socket.on('startInvest', onStartInvest);

32 Expected 'socket' at column 17, not column 7. socket.on('startHunt', onStartHunt);

32 'onStartHunt' was used before it was defined. socket.on('startHunt', onStartHunt);

33 Expected 'socket' at column 17, not column 7. socket.on('testWord', onTestWord);

33 'onTestWord' was used before it was defined. socket.on('testWord', onTestWord);

34 Expected '}' at column 13, not column 5. });

35 Expected '}' at column 9, not column 3. };

35 Missing space between '}' and ';'. };

35 Unexpected ';'. };

38 Expected 'function' at column 9, not column 3. function onStartInvest() {

39 Expected 'var' at column 13, not column 5. var TIME_MS = 3.0e4;

40 Expected 'var' at column 13, not column 5. var TIME_INTERVAL_MS = 100.0;

40 Combine this with the previous 'var' statement. var TIME_INTERVAL_MS = 100.0;

41 Expected 'var' at column 13, not column 5. var numPoints = TIME_MS / TIME_INTERVAL_MS;

41 Combine this with the previous 'var' statement. var numPoints = TIME_MS / TIME_INTERVAL_MS;

42 Expected 'var' at column 13, not column 5. var self = this;

42 Combine this with the previous 'var' statement. var self = this;

42 Too many errors. (22% scanned). var self = this;

All of these issues have been resolved; by this I mean that we learned in class that no matter what most static analyzers will still find issue with your code, even after you have fixed them. So we fixed all the fixable issues.





