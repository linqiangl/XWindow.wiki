Welcome to the XWindow wiki!
 /*
   xtester 的编译命令如下:

　　gcc xtester.c-o xtester -lXtst -lX11 -L/usr/X11R6/lib
   */
********************************************************************************
xspy.c

Record X11 keypress events to a log file — Edit

Original: Jon A. Maxwell
Rework:   Mitchell Perilstein

Very crude (and buggy!) way to record X keydown events to a log file. YMMV.
********************************************************************************