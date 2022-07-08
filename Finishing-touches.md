Creating console applications using this Terminal framework is not hard, uh? There are just a few more things for you to take note to wrap up.

If you look closely, you will see I didn't use the `Show()` method to show the `BookInfoHelpMap` on the previous example. The `ShowWindow()` method allows for smaller maps to be shown, not hiding the contents of the previous map completely. Any map shown using `ShowWindow()` will be automatically centered on the screen, unless the initial application settings specify another position. Although as many maps can be show as this at the same time, it is strongly discouraged.

Closing a map does not mean the map instance will be disposed, *au contraire* if you call `Show()` on it again, the closed map will be shown again and will remember any values that were previously passed to or edited through it.

You can drop all maps and immediately terminate the current application by calling the static method `Application.Exit()`. It also allows you to pass a return code that can be returned by your application to the underlying shell, if needed. No events regarding closing and deactivating of maps on the navigation stack will be further processed, just like if an error had occurred (thus the default return code for calling `Exit()` is `-1`).

Terminal application can be deployed to remote users using SSH and even display a custom login map as part of your application. The trick to not having the user type two passwords (one for the SSH session and one for your application) is to configure an SSH connection authenticated by certificate and disable by password (some may disavow, but using a single account with the least privileges for SSH and manage login and permissions through your app does the job -- don't get me started but that's exact what web applications do, except for the certificate authentication). 

Out of curiosity, PF*n* keys are actually just regular F*n* keys when they were called *program function keys* in the old days. You can even find pictures of old keyboards that printed the keys as this. Feel free to spell them as you want, after all it is just text.

## Guidelines for terminal UIs

If the modern developer has little to no contact at all with developing an actual console application, I might not be exaggerating to say their familiarity with the mainframe design is absolute zero. Thus, I believe it will be useful, even to those of the Old Guard, to outline a few guidelines that may help while designing a map:

* Use standardised headers for your maps throughout your application, it will also help you reduce your time designing them.

* Always put in your maps a (unique) title that helps users identify where they are/what are they doing. Numbering them might also help you identify screens where your users might be having problems.

* Always have a field to display error messages to the user on the bottom of the screen, usually it goes above the list of the function keys of the map.

* Function keys and the description of their actions must follow on the bottom of the screen, usually below the error field.

* The Terminal toolkit will allow for many keys and combinations with modifier keys to be captured and handled but whenever you can prefer using only F*n* keys for actions.

* It isn't exactly mainframe programming practice but you may use the method `MoveFocus()` on a map to move focus to a field related to an error message so the user immediately knows where the error message comes from (using an active field colour will help drawing the user's attention to that field).

* If you are planning on developing a really big Terminal application, make sure you don't stack too many maps on your navigation stack, watch for the memory limits of the server machine it will run on later (and the number of concurrent users).

* UX would mandate that you pay attention to the fact that terminal colours can be overridden by each user and there are even sites where users share their set of choice, like [Gogh](https://gogh-co.github.io/Gogh/). Some sets even reduce all colours to a palette of just two. IMHO, I wouldn't consider this much since each colour value in a terminal is meant to have convey a specific colour.

Also note that there is absolutely no demand that you follow these guidelines, you might just find out that another set of rules that works best for you, your applications and/or your users, or even they may be enforced by your organisation.