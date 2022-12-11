## DCA Trailing stoploss and profit bot helper named `trailingstoploss_tp.py`
Type = stop loss

### What does it do?

It will change the trailing stoploss (and optionally the profit %) of a DCA deal when the profit % is above the activation-percentage setting. Works for both long and short deals.

### How does it work?

The bot does run on two intervals; a check interval to check the active deals and one for monitoring deals with a stoploss set. For the trailing stoploss a shorter interval is required, in order to keep the deal up to date.

Both intervals perform the same steps. First the bots are read, their active deals are checked for profit %.
If the value is above or equal to activation-percentage, the initial SL is calculated, like so:  

`new_stoploss = initial-stoploss + (actual_profit_percentage - activation_percentage)`

This script also supports a configurable timeout for the stoploss, which will be activated (and updated) when the stoploss is activated. For example, with a timeout of 60 seconds, 3Commas will sell the deal (market order) when after 60 seconds the current price is still below the set stoploss price.

The take profit can also be increased using the `tp-increment-factor` and the calculation is like this:

`new_takeprofit = takeprofit + ((actual_percentage - activation_percentage) * tp-increment-factor)`

Configuring the `tp-increment-factor` to 0.0 will disable the increment and leave the TP untouched to what is configured in the bot.

Do note that extra profit is directly included if the `increment-factor` is greater than 0.0! So, for example, when the `activation-percentage` is set to 3.0% and the `actual profit` is 3.2%, this 0.2% is immediately added to the `initial-stoploss`.

The last profit percentage of the deal is stored to be used for next iterations, so the bot only evaluates deals for which the % profit has increased to avoid unnecessary processing. In the calcutions shown above the `current` and `last` profit percentage will then be used.

While processing the deals, the script will keep track of:
- The number of deals with SL activated, which is required to determine which time interval (check or monitor) to use.
- The active deals. Deals which where monitored before and are not active anymore (closed) are removed from the database in order to prevent an every growing database.

Then the bot helper will sleep for the set interval time, after which it will repeat these steps.

This script can be used for multiple bots with different TSL and TP settings by creating multiple tsl_tp_ sections in the configuration file. Each section is processed as described above. Make sure each section starts with tsl_tp_ between the square brackets, what follows does not matter and can be used to give a descriptive name for yourself.

### Advanced configuration
This script supports some advanced configuration which should be understood! The basic purpose is to provide a trailing stoploss and optionally increasing take profit. When a deal starts to make profit the price will go up and down and therefor some space should be available to do so. So, for example, at 2% the SL can be set around 0.5% so the 1.5% can be used to go up and down. When the profit increases, for example to 4%, you may want to set the SL to 3% to avoid missing some profit (otherwise the SL would still be around 2%, depending on the `sl-increment-factor`). And sometimes, you just want to prevent a deal going down and rather have a fixed SL at a certain percentage.

The great thing is; this is all possible with this script. The `config` of each section can contain one or more configurations which will be used. Make sure the configuration are in order, increasing in `activation-percentage`! As example:
- The first configuration could have a lower `activation-percentage` of 2.0%, an `initial-stoploss-percentage` of 0.5% and the `increment-factors` are set to 0.0 (disabled).
- The second configuration could have a `activation-percentage` of 3.0%, an `initial-stoploss-percentage` of 2.0% and the `increment-factors` are greater than 0.0 (enabled).
This will result in a fixed SL of 0.5% when the profit reaches 2.0%. Even when the price or market dumps, you don't end up with a red bag because of this SL. Between 2.0% and the 3.0%, the SL remains untouched. As soon as the profit reaches the 3.0%, the second configuration will be used and the SL is directly set to 2.0%; and from there the trailing starts. 

See the configuration below as an example on how to achieve this.

Note: the config is order sensitive! This means it must be sorted by having the lowest `activation-percentage` first and only increasing. When you want to apply different rules for the same `activation-percentage` based on the `activation-so-count`, you must sort it by increasing `activation-so-count`.

### In depth
The percentages and how the stoploss works at 3C can be confusing. Please read the following document to understand this better: [in-depth](docs/trailingstoploss_tp-in-depth.pdf)


Author of this script is [amargedon](https://github.com/amargedon).


### Configuration

This is the layout of the config file used by the `trailingstoploss_tp.py` bot helper:

- **timezone** - timezone. (default is 'Europe/Amsterdam')
- **check-interval** - update interval in Seconds when no deals with SL are active. (default is 120)
- **monitorinterval** - update interval in Seconds when there are deals with SL active. (default is 60)
- **debug** - set to true to enable debug logging to file. (default is False)
- **logrotate** - number of days to keep logs. (default = 7)
- **3c-apikey** - your 3Commas API key value.
- **3c-apisecret** - your 3Commas API key secret value.
- **notifications** - set to true to enable notifications. (default = False)
- **notify-urls** - one or a list of apprise notify urls, each in " " seperated with commas. See [Apprise website](https://github.com/caronc/apprise) for more information.
- *[tsl_tp_]*
- **botids** - a list of bot id's to manage separated with commas.
- **config** - a list of objects with the settings for that percentage.
- *object*
- **activation-percentage** - from % of profit this object is valid for.
- **initial-stoploss-percentage** - % of stoploss to set when activation-percentage is reached.
- **sl-timeout** - stoploss timeout in seconds. (default = 0)
- **activation-so-count** - don't activate before this number of safety order's are active for deal. (default = 0)
- **sl-increment-factor** - % to increase the SL with, based on % profit after activation-percentage.
- **tp-increment-factor** - % to increase the TP with, based on % profit after activation-percentage.

Example: (keys are bogus)
```
[settings]
timezone = Europe/Amsterdam
check-interval = 120
monitor-interval = 60
debug = False
logrotate = 7
3c-apikey = 4mzhnpio6la4h1158ylt2
3c-apisecret = 4mzhnpio6la4h1158ylt4mzhnpio6la4h1158ylt4mzhnpio6la4h1158ylt4mzhnpio6la4h1158ylt4mzhnpio6la4h1158ylt4mzhnpio6la4h1158ylt4mzhnpio6la4h1158ylt4mzhnpio6la4h1158ylt
notifications = True
notify-urls = [ "tgram://9995888120:BoJPor6opeHyxx5VVZPX-BoJPor6opeHyxx5VVZPX/" ]

[tsl_tp_default]
botids = [ 123456 ]
config = [{"activation-percentage": "2.0","initial-stoploss-percentage": "0.5","sl-timeout": "0","activation-so-count": "0","sl-increment-factor": "0.0","tp-increment-factor": "0.0"},{"activation-percentage": "3.0","initial-stoploss-percentage": "2.0","sl-timeout": "800","activation-so-count": "0","sl-increment-factor": "0.4","tp-increment-factor": "0.4"}]

```

### Example output

![Trailingstoploss_tp](images/trailingstoploss_tp.png)
