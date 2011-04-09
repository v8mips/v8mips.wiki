At this time I am running cctest, mjsunit, and mozilla suites only.

Update April 8, commit d00a8b5, bleeding_edge

    mips always-full-compiler results, Fri Apr  8 20:34:09 PDT 2011: 
    cctest   [01:16|%100|+759|-0]:Done 
    mjsunit  [02:30|%100|+701|-1]:Done 
    mozilla  [09:01|%100|+1939|-1]:Done 

    mips always-full-compiler DEBUG results, Fri Apr  8 20:17:15 PDT 2011: 
    cctest   [07:57|%100|+759|-1]:Done 
    mjsunit  [19:25|%100|+699|-2]:Done 
    mozilla  [50:32|%100|+1933|-1]:Done 

Update Mar 31, commit 57897abf, bleeding_edge

    Test mode: normal
    mips results, Thu Mar 31 23:10:07 PDT 2011: 
    cctest   [01:08|%100|+798|-1]:Done 
    mjsunit  [02:22|%100|+697|-2]:Done 
    mozilla  [04:40|%100|+1937|-3]:Done 
    
    mips DEBUG results, Fri Apr  1 00:18:54 PDT 2011: 
    cctest   [10:31|%100|+799|-1]:Done 
    mjsunit  [18:05|%100|+696|-2]:Done 
    mozilla  [31:35|%100|+1933|-1]:Done 
    
     
    Test mode: --always-full-compiler

    mips always-full-compiler results, Thu Mar 31 23:31:38 PDT 2011: 
    cctest   [01:13|%100|+798|-1]:Done 
    mjsunit  [02:14|%100|+697|-5]:Done 
    mozilla  [05:12|%100|+1929|-11]:Done 
    
    mips always-full-compiler DEBUG results, Fri Apr  1 00:32:04 PDT 2011: 
    cctest   [08:51|%100|+799|-1]:Done 
    mjsunit  [14:42|%100|+692|-9]:Done 
    mozilla  [32:13|%100|+1921|-13]:Done 
    
Update Mar 28, way too long since I last updated this:

    Test mode: normal, commit id commit 69cb74a6, from v8m-rb bleeding_edge.

    mips results, Mon Mar 28 12:45:05 PDT 2011: 
    cctest   [01:32|%100|+798|-0]:Done 
    mjsunit  [02:18|%100|+695|-4]:Done 
    mozilla  [04:35|%100|+1930|-10]:Done 
    
    mips DEBUG results, Mon Mar 28 16:07:40 PDT 2011: 
    cctest   [13:52|%100|+799|-0]:Done
    mjsunit  [17:22|%100|+695|-3]:Done 
    mozilla  [30:50|%100|+1936|-4]:Done 
    
Update Feb 16. Full-codegen is finished, and current thru Google's Nov 4 timeframe. The better test results include the benefits of using full-codegen on debugger test, and on several recent bug-fixes.

    Test mode: normal
    
    mips results, Wed Feb 16 16:07:08 PST 2011: 
    cctest   [00:06|%100|+710|-23]:Done 
    mjsunit  [00:51|%100|+555|-7]:Done 
    mozilla  [03:08|%100|+1929|-11]:Done 
    
    mips DEBUG results, Wed Feb 16 16:37:58 PST 2011: 
    cctest   [00:56|%100|+706|-28]:Done 
    mjsunit  [06:31|%100|+555|-7]:Done 
    mozilla  [19:16|%100|+1933|-7]:Done 

    Test mode: --always-full-compiler

    mips results, Tue Feb 15 22:24:12 PST 2011: 
    cctest   [00:06|%100|+712|-21]:Done 
    mjsunit  [00:57|%100|+555|-7]:Done 
    mozilla  [03:16|%100|+1924|-16]:Done 
    
    mips DEBUG results, Tue Feb 15 22:55:42 PST 2011: 
    cctest   [00:56|%100|+708|-26]:Done 
    mjsunit  [06:54|%100|+555|-7]:Done 
    mozilla  [19:31|%100|+1928|-12]:Done 

Update after mips commit 65693e, followed by a merge, merge commit is 16c2b25. We lost 2 cctests today
(new debugger tests DebugStepNamedStoreLoopFull & DebugStepNamedStoreLoopOptimizing), plus one more
since the last time I pushed these results.

    mips results, Wed Jan 12 22:17:01 PST 2011: 
    cctest   [00:06|%100|+655|-46]:Done 
    mjsunit  [00:47|%100|+525|-20]:Done 
    mozilla  [02:01|%100|+1909|-31]:Done 
    
    mips DEBUG results, Wed Jan 12 22:42:02 PST 2011: 
    cctest   [00:56|%100|+652|-50]:Done 
    mjsunit  [05:56|%100|+525|-20]:Done 
    mozilla  [15:45|%100|+1912|-28]:Done 

Update from Nov 28, after mips commit d7e17a84. Note that Mozilla tests were updated from cvs, per commit: ec469718

    mips results, Mon Nov 29 01:11:47 PST 2010: 
    cctest   [00:06|%100|+640|-43]:Done 
    mjsunit  [00:48|%100|+508|-19]:Done 
    mozilla  [01:42|%100|+1917|-24]:Done 

    mips DEBUG results, Mon Nov 29 01:08:28 PST 2010: 
    cctest   [00:53|%100|+637|-47]:Done 
    mjsunit  [02:54|%100|+494|-33]:Done 
    mozilla  [06:11|%100|+1915|-26]:Done

Update from Nov 22, a string bugfix helped out mozilla tests. This is merged to google commit 57d94cbf (no mips fix yet, though)

    mips results, Mon Nov 22 23:11:18 PST 2010: 
    cctest   [00:33|%100|+636|-43]:Done
    mjsunit  [00:48|%100|+499|-20]:Done 
    mozilla  [01:38|%100|+1727|-23]:Done 
    
    mips DEBUG results, Mon Nov 22 23:26:28 PST 2010: 
    cctest   [00:52|%100|+633|-47]:Done 
    mjsunit  [02:51|%100|+486|-33]:Done 
    mozilla  [05:57|%100|+1726|-24]:Done 
    
Update from Nov 21, more debugger test fail in mjsunit. See issue 77.

      mips results, Sat Nov 20 18:47:41 PST 2010: 
      cctest   [00:06|%100|+631|-43]:Done 
      mjsunit  [00:47|%100|+499|-18]:Done   -- see below, 2 new fails.
      mozilla  [01:38|%100|+1724|-26]:Done 
      
      mips DEBUG results, Sat Nov 20 19:04:30 PST 2010: 
      cctest   [00:54|%100|+628|-47]:Done 
      mjsunit  [02:50|%100|+485|-32]:Done 
      mozilla  [06:03|%100|+1721|-29]:Done 

Update from Nov 18. Added a debugger commit, please see issue 77. This commit degraded the cctest numbers to this:

    mips results, Thu Nov 18 22:51:55 PST 2010: 
    cctest   [00:06|%100|+630|-44]:Done 
    mjsunit  [00:48|%100|+499|-16]:Done 
    mozilla  [01:40|%100|+1725|-25]:Done 
    
    mips DEBUG results, Thu Nov 18 22:22:07 PST 2010: 
    cctest   [00:54|%100|+627|-48]:Done 
    mjsunit  [02:50|%100|+487|-28]:Done 
    mozilla  [05:59|%100|+1722|-28]:Done

Before commit cf97c35525, we had these numbers

    mips results, Thu Nov 18 15:24:08 PST 2010: 
    cctest   [00:06|%100|+635|-27]:Done 
    mjsunit  [00:47|%100|+498|-15]:Done 
    mozilla  [01:39|%100|+1725|-25]:Done 

    mips DEBUG results, Thu Nov 18 15:19:45 PST 2010: 
    cctest   [00:53|%100|+631|-32]:Done 
    mjsunit  [02:50|%100|+484|-29]:Done 
    mozilla  [05:59|%100|+1722|-28]:Done

Note that these numbers do vary +/- 1 test from run to run.

Updates from Nov 8, after commit 88d740766db1d.

    mips results, Mon Nov  8 22:25:12 PST 2010: 
    cctest   [00:07|%100|+617|-25]:Done 
    mjsunit  [00:45|%100|+491|-18]:Done
    mozilla  [01:41|%100|+1724|-26]:Done 

    mips DEBUG results, Mon Nov  8 22:37:55 PST 2010: 
    cctest   [00:53|%100|+614|-29]:Done 
    mjsunit  [02:45|%100|+478|-31]:Done 
    mozilla  [06:03|%100|+1723|-27]:Done 

Here are updates from Nov 4. This merges all outstanding commits from RTRK, HomeJinni, as well as the remaining fixes that we had not brought over from v8mips. I _think_ we now have everything from v8mips, and that repo can be officially retired.

Most recent commit ID on master branch is https://github.com/paul99/v8m-rb/commit/c1f30a94afde161a8284e68f1e9582e55ef9bdb3

    mips results, Thu Nov  4 20:41:05 PDT 2010: 
    cctest   [00:06|%100|+608|-25]:Done 
    mjsunit  [00:46|%100|+489|-16]:Done 
    mozilla  [01:48|%100|+1724|-26]:Done 
  
    mips DEBUG results, Thu Nov  4 20:52:02 PDT 2010: 
    cctest   [00:56|%100|+605|-29]:Done 
    mjsunit  [02:45|%100|+477|-28]:Done 
    mozilla  [06:02|%100|+1723|-27]:Done 


Note that there are many errors (in numbers below) in this repo for mips, that are _not_ in the v8mips repo. We do not have all our code here yet, waiting to get past a couple non-mips commits in the merge, and then we will bring in the rest of our fixes.

Here are the mips numbers after commit 4df911e006105e35451688cd9cc3f8433a59d8ea on Oc 19.

      mips results, Tue Oct 19 22:35:45 PDT 2010: 
      cctest   [00:06|%100|+573|-58]:Done 
      mjsunit  [00:45|%100|+455|-46]:Done 
      mozilla  [01:38|%100|+1723|-27]:Done 

      mips DEBUG results, Tue Oct 19 22:50:22 PDT 2010: 
      cctest   [00:51|%100|+567|-65]:Done 
      mjsunit  [02:36|%100|+444|-57]:Done 
      mozilla  [05:56|%100|+1721|-29]:Done 

Here are the results for mips, after this commit: 5145764235baa16f4cb81d2af309b03e6c8f8c77 on Oct 17, 2010.

    mips results, Sun Oct 17 23:07:55 PDT 2010: 
    cctest   [00:06|%100|+573|-58]:Done 
    mjsunit  [00:46|%100|+454|-47]:Done 
    mozilla  [01:37|%100|+1719|-31]:Done 

    mips DEBUG results, Sun Oct 17 23:18:45 PDT 2010: 
    cctest   [00:51|%100|+567|-65]:Done 
    mjsunit  [02:40|%100|+443|-58]:Done 
    mozilla  [05:58|%100|+1719|-31]:Done 

Here are the results from the other architectures from this repo:


    arm results, Sun Oct 17 21:38:23 PDT 2010: 
    cctest   [00:05|%100|+598|-0]:Done 
    mjsunit  [00:22|%100|+499|-0]:Done 
    mozilla  [01:17|%100|+1744|-6]:Done 
    
    x86 (32) results, Sun Oct 17 21:40:01 PDT 2010: 
    cctest   [00:03|%100|+609|-0]:Done 
    mjsunit  [00:03|%100|+500|-0]:Done 
    mozilla  [00:39|%100|+1750|-0]:Done 

    x86 (64) results, Sun Oct 17 21:48:10 PDT 2010: 
    cctest   [00:18|%100|+628|-0]:Done 
    mjsunit  [00:03|%100|+500|-0]:Done 
    mozilla  [00:39|%100|+1750|-0]:Done 

    x86 (64) DEBUG results, Sun Oct 17 22:58:08 PDT 2010: 
    cctest   [00:51|%100|+628|-1]:Done 
    mjsunit  [00:49|%100|+498|-2]:Done 
    mozilla  [01:47|%100|+1750|-0]:Done 
