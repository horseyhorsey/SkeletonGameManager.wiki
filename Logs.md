## Log Views

#### SkeletonGame Logs

When a game is launched through the UI logs are produced after each run in the game folder.

You could run it through the sg_runner.exe to get the same result outside of using SGM if desired. This just saved me editing Python source to print logs.

![text](img/log_sg.jpg)

As is displayed here, this is a nice helper to debug your game. Clearly indicating your log levels saving some time.

//TODO: Filtering

#### Visual Pinball Log

Games that have been played through the VP_COM Visual Pinball simulator produces a log in 

	P-ROC/Shared/log.txt

![text](img/log_vp.jpg)


#### SkeletonGameManager Logs

This is just to view the SGM logs. If something is going wrong loading your game you can check in here and see if the errors have been logged.

![text](img/log_sgm.jpg)
