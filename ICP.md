## ICPRegistration
reference point cloud をtarget point cloud と一致させようとする．

### Sample Launch
```
roslaunch jsk_pcl_ros sample_icp_registration.launch
```
ただし，`jsk_pcl_ros/sample/data/2016-10-26-02-09-51_coffee_cup'が存在しないので，少しいじる.
- 2016-10-26-02-09-51_coffee_cup.bag
  - .bag：流れているROSトピックを保存する機能がrosbagで．その拡張子(参考:[ROS講座29 rosbagを使う](https://qiita.com/srs/items/f6e2c36996e34bcc4d73))
  - jsk_pcl_ros_utils/sample/data/bunny.bagに変更
- 2016-10-26-02-09-51_coffee_cup.pcd
  - jsk_pcl_ros_utils/sample/data/bunny.pcdに変更
ただ，.bagファイルの方は用意していない．
なので，現状このサンプルは動かせない．

しかし，そもそも，ICPはやるつもりないので，(referenceとtargetの位置合わせが難しい)から，一旦保留．
### 参考
[ICPRegistration](https://jsk-docs.readthedocs.io/projects/jsk_recognition/en/latest/jsk_pcl_ros/nodes/icp_registration.html?highlight=icp)