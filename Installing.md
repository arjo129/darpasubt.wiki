Here is one way to install `subt` with Catkin.

Make the workspace.
```
[koo@hp ~]$ mkdir -p subt_ws/src
[koo@hp ~]$ cd subt_ws/
[koo@hp subt_ws]$ pwd
/home/koo/subt_ws
```

Clone repos.
```
[koo@hp subt_ws]$ ls
src
[koo@hp subt_ws]$ git clone https://github.com/osrf/subt.git
[koo@hp subt_ws]$ git clone https://github.com/arjo129/darpasubt.git
[koo@hp subt_ws]$ git clone https://github.com/lekoook/h_comms.git
[koo@hp subt_ws]$ ls
darpasubt  h_comms  src  subt
```

Symlink the packages you want.
```
[koo@hp subt_ws]$ cd src/
[koo@hp src]$ pwd
/home/koo/subt_ws/src
[koo@hp src]$ ls -l
total 0
[koo@hp src]$ ln -s ../subt/ .
[koo@hp src]$ ln -s ../darpasubt/src/teleop_twist_keyboard/ .
[koo@hp src]$ ln -s ../h_comms/{noroute_mesh,rospy_message_converter,simple_comms}/ .
[koo@hp src]$ ls -l
total 20K
lrwxrwxrwx 1 koo koo 24 Dec 16 11:58 noroute_mesh -> ../h_comms/noroute_mesh/
lrwxrwxrwx 1 koo koo 35 Dec 16 12:00 rospy_message_converter -> ../h_comms/rospy_message_converter/
lrwxrwxrwx 1 koo koo 24 Dec 16 11:49 simple_comms -> ../h_comms/simple_comms/
lrwxrwxrwx 1 koo koo  8 Dec 16 11:48 subt -> ../subt/
lrwxrwxrwx 1 koo koo 39 Dec 16 11:53 teleop_twist_keyboard -> ../darpasubt/src/teleop_twist_keyboard/
```

Install.
```
[koo@hp src]$ cd ..
[koo@hp subt_ws]$ source /opt/ros/melodic/setup.bash
[koo@hp subt_ws]$ catkin_make install
```