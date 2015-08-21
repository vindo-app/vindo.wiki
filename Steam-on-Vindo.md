In order to run Steam on Vindo, you will need to do a small hack.

1. Open WineCfg.

![](http://i.imgur.com/8GcCBxq.png)

2. Click the Libraries tab.

![](http://i.imgur.com/r6dqNdQ.png)

3. Type "dwrite" (no quotes) into the "New override for library:" combo box and click Add.

![](http://i.imgur.com/6dPbA7W.png)

4. Click the Edit button, and change to Disabled.

![](http://i.imgur.com/wZwQ8kw.png)

5. Click OK.

You can now run Steam by downloading and running the installer.

This workaround will not be necessary in the next release of Vindo.

If you want to know what's going on, it's that Steam uses dwrite to render text, and Wine's dwrite is not good enough to actually do that. So we disable that, and Steam uses standard text rendering instead.