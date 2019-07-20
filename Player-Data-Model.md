Every feautrue in the plugin use another file that store player data. There is easy way to register new storage. To do this we need three new classes. For example our feauture has a name `Rewards`:
* `RewardsPlayerDataConfig` - contains getters and setters for all values in the player data file
* `RewardsPlayerDataLogic` - store data gotten from getters, contains methods modifing and saving that
* `RewardsPlayerDataProvider` - gives a method to get `RewardsPlayerDataLogic` for any player
  
**RewardsPlayerDataConfig.java**
```java
public class RewardsPlayerDataConfig extends PlayerDataConfig {
    public RewardsPlayerDataConfig(Player p) {
        // I'm pointing a filename where is stored data about player p
        super("rewards", p);
    }
}
```
**RewardsPlayerDataLogic.java**
```java
public class RewardsPlayerDataLogic extends PlayerData<RewardsPlayerDataConfig> {
    public RewardsPlayerDataLogic(RewardsPlayerDataConfig config) {
        super(config);
    }
}
```
**RewardsPlayerDataProvider.java**
```java
public class RewardsPlayerDataProvider extends PlayersDataProvider<RewardsPlayerDataLogic, RewardsPlayerDataConfig> {
    // Creating config for given player
    @Override
    public RewardsPlayerDataConfig playerDataConfig(Player p) {
        return new RewardsPlayerDataConfig(p);
    }

    // Creating logic of this data based on config
    @Override
    public RewardsPlayerDataLogic playerDataFromStorage(RewardsPlayerDataConfig config) {
        return new RewardsPlayerDataLogic(config);
    }
}
```
**Main plugin class**  
You also need to create a instance of `RewardsPlayerDataProvider`.
```java
class MMPlugin extends JavaPlugin {
    private RewardsPlayerDataProvider rewardsPlayerDataProvider;
    // [...]

    @Override
    public void onEnable() {
        rewardsPlayerDataProvider = new RewardsPlayerDataProvider();
        // [...]
    }
}
```
Now you can use player data, for example:
```java
RewardsPlayerDataLogic rewardsPlayerDataLogic = rewardsPlayerDataProvider.getPlayerDataLogic(player);
rewardsPlayerDataLogic.addNewReward(...); // example
```