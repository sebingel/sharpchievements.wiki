If you show the `AchievementNotificationWindow` and close your Application shortly after, it won't affect the `AchievementNotificationWindow`. Your application is long closed but the `AchievementNotificationWindow` will still play its animation to the end.
This can be avoided by calling the constructor `public AchievementNotificationWindow(Achievement achievement, Window window)` which will automatically subscribe to `window.Closing` and close the `AchievementNotificationWindow`.
If you do not call this constructor you currently have to do the following to close the AchievementNotificationWindow when your application closes:

1. define a class variable to hold the instance of AchievementNotificationWindow
2. subscribe to AchievementNotificationWindow.Completed when you instantiate AchievementNotificationWindow
3. in the Completed Method unsubscribe and Close AchievementNotificationWindow

***
    private AchievementNotificationWindow w;

    private void AchievementManagerAchievementCompleted(Achievement achievement)
        {
            w = new AchievementNotificationWindow(achievement, this);
            w.Completed += W_Completed;
            w.Show();
        }

        private void W_Completed(AchievementNotificationWindow w)
        {
            w.Completed -= W_Completed;
        }

        private void Window_Closed(object sender, System.EventArgs e)
        {
            if(w != null)
                w.Close();
        }
***