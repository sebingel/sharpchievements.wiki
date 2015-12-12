To display an `AchievementNotificationWindow` in order to notify the user of the unloced `Achievement` you need to subscribe to the `AchievementCompleted` event of the `AchievementManager`:
`AchievementManager.GetInstance().AchievementCompleted += AmAchievementCompleted;`
And implement the subscribing method like this:

``` c#
private void AmAchievementCompleted(Achievement achievement)
{
    new AchievementNotificationWindow(achievement, this).Show();
}
```

**TBC**