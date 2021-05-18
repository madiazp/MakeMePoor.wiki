# MakeMePoor
## Philosophy
This project consist in make a bot that generate a little income passively by trading different digital assets by using a fixed strategy. This project is mostly for fun and educational purposes but it is also fueled by greed. The general idea is maintain the strategy simple and elegant, guided by statistics and historical behavior of the market, nothing more. These ideas are based on the developers intuition and not in any serious investigation.

In the first version we use the [Bitfinex API](https://docs.bitfinex.com/docs) to trade cryptocurrency tickets. We use margin to access to short and long positions capabilities.

## Fundamentals

### Market Movement

We recognize that a market have 2 fundamental movements: ranging and trending. When a market is ranging in a span of time the lows and highs do not increase or decrease consistently, but instead draw a horizontal zig-zag bounded in a tunnel and move below and above the average price. The trending market instead have a clear movement. The highs are more high and the lows are more low each time. Usually they price move bellow or above the avarage price depending of the movement of the trending.

### Statistics behavior

The market action is based in human (and human programed bots) behavior so its movement is mostly random and unpredictable, and whomever who thinks different is a fool (fight me). But is bounded somehow in statistic parameters. As we state is impossible to be right 100% of the times but we need to only be 50%+ right, and if in those 50% times we make a profit bigger than the other 50% losses we are good. So in order to ensure a good strategy we need to base it in a somewhat consistent statistic tools. We choose 2 different tools: Bollinger bands and EMAs.

**Bollinger bands.**

The [bollinger bands](https://www.investopedia.com/terms/b/bollingerbands.asp) are a simple tools made by the SMA of the price (the close price of a candle) bounded by its standard deviation. So for a price _p_ we have the center _SMA(p)_, the upper band _SMA(p)+k*sd(p)_ and the lower band _SMA(p)-k*sd(p)_, Where k is a parameter of election (ussually _k=2_). Is a pretty good indicator because price tend to bounce between the bands. So when a price break off a Bollinger band the price usually tend to invert the movement in ranging markets.

**EMA**

The [Exponential Moving Average](https://www.investopedia.com/terms/e/ema.asp) is a famous indicator in market movement used to check for trending market (movements below or above it), a resistance or support point, and a home point, where price tend not to move so far away from it except in high volatility times.

## Strategy

### Conditions

We use Bollinger Band as a event driver and the EMA as a market movement indicator. In this version we operate only in ranging markets.

### Spikes

Whenever the price break through a Bollinger band a certain % We declare a spike in the price. When a spike is detected a flag is raised and, if the conditions are met, we start a position that reverse the band. So if the price break through a lower band the bot will start a long position. And if the price break the upper band the bot starts a short position.

### Target

The bot set a certain % of profit as a target, usually is the lower price of the candle for shorts and the higher price for longs. A better target definition is yet to be set. In general the bot is not that greedy (is a shy boy) And until we don't get a more consistent target we will stick with. Remember! Consistency > greed.

### Stop loss

A stop loss is set for every trade. The stop loss is executed by the bot and is not included in the position open on bitfinex.

### Stall Market liquidation (EMA-stop)

There are some moments where the market stall or have indecision movement. This moments are detected when *in an ongoing trade* the price cross the EMA a trigger-amount of times (3 times for example) inside the Bollinger bands. If the stall is detected the position is liquidated since the indicators are distorted and is more difficult to met the target price.

## Structure

The app is build as:

![flow](https://github.com/madiazp/MakeMePoor/blob/develop/assets/flow.png)

Where:

* Comms is the module for communication with the external API REST (bitfinex), retrieve the candles and make the orders.
* Engine is the module where the CoinChannel is defined. The CoinChannel is a stand-alone struct that have the inner state of a market running a strategy. It has its funds, symbol, time frame, indicators span, market state, targets, and params.
* Strategy is where the state machine of a CoinChannel is defined and operates by the main strategy of the bot. It provides different detectors and use the indicator to make the market decisions. The Strategy module is agnostic of what CoinChannel is running it and itself is stateless.
* Indicators is where the different mathematics tools are defined. Is used by the Strategy module to make decision and define detectors of events.
* Utils is a module where various utilities are defined, such as text format, display and alert functions, and everything that is used in the code but is not part of any mechanical part.
* Storage is a module where the helpers, that provide persistence to the data, are defined. 


