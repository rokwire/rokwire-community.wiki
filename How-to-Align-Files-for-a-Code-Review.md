One technical exercise you might want to master before issuing a pull request is to make sure the files you submit are aligned with the files in the corresponding Rokwire repository. This allows for maximally efficient code review. But why is this important? Software development, particularly debugging, relies heavily on identifying code by its line number. If you are using a third-party integration, these line number correspondences can become misaligned. In addition, typos and bugs introduced at the Pull Request stage and not caught tend to propagate to later versions of the code. The best way to restore this order (as much as you can) and maintain overall code quality is to do a side-by-side visual inspection (images below, click to enlarge). 

<P>
<IMG height = 300 width = 700 SRC="https://github.com/rokwire/rokwire-community/blob/master/Media%20Assets/align-1.png">
</P>

In this example, we are comparing string files between a fork and the main development repository on Rokwire Github. The windows are docked side-to-side, which allows one to do a line-wise comparison. 

<P>
<IMG height = 300 width = 700 SRC="https://github.com/rokwire/rokwire-community/blob/master/Media%20Assets/align-2.png">
</P>

This visual arrangement is optimal for detecting misalignments due to missing tabs or extra/missing lines. This also allows for one to identify typos and other errors and do a better job of code review. 

<P>
<IMG height = 300 width = 700 SRC="https://github.com/rokwire/rokwire-community/blob/master/Media%20Assets/align-3.png">
</P>

<P>
<IMG height = 300 width = 700 SRC="https://github.com/rokwire/rokwire-community/blob/master/Media%20Assets/align-4.png">
</P>