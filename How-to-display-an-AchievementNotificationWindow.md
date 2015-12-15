To display an `AchievementNotificationWindow` in order to notify the user of the unlocked `Achievement` you need to subscribe to the `AchievementCompleted` event of the `AchievementManager`:
`AchievementManager.GetInstance().AchievementCompleted += AmAchievementCompleted;`
And implement the subscribing method like this:

``` c#
private void AmAchievementCompleted(Achievement achievement)
{
    new AchievementNotificationWindow(achievement, this).Show();
}
```
The easiest way to open an `AchievementNotificatonWindow` is by calling the `AchievementNotificationWindow(Achievement achievement, Window window)` constructor. The `AchievementNotificatonWindow` will be displayed in the bottom right corner of the given `Window` and will be closed when the given `Window` is closed.

With every other constructor you have to refer to ["How to close an AchievementNotificationWindow when the Apllication closes"](https://github.com/sebingel/sharpchievements/wiki/How-to-close-an-AchievementNotificationWindow-when-the-Application-closes) to close the `AchievementNotificatonWindow`.