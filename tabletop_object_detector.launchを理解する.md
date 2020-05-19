# [tabletop_object_detector.launch](https://github.com/jsk-ros-pkg/jsk_recognition/blob/master/jsk_pcl_ros/sample/tabletop_object_detector.launch)

- これは一週間プロジェクトのPR2 tabletop graspでも使われていた.
- 平面を除去した点群をeuclidean clusteringするためのサンプル.
 
## とりあえず立ち上げる
xtionをつなげてから起動
![Screenshot from 2020-05-17 20-06-03](https://user-images.githubusercontent.com/42209144/82318203-6ac70600-9a0a-11ea-9fa8-3cc01f33c80d.png)

## launchファイルの中身をみる
### openni driver
`openni.launch`を起動．このファイル単体では立ち上がらず，yamlファイルが必要．

### visualization
`openni_tabletop.rviz`を起動．でも，写真を見ると，tabletop？？となる．

### tabletop object detection
- 以下全てpkg="nodelet" type="nodelet"
  - nodeletは，メモリコピー無しでノード間通信を行って通信高速化．
- jsk_pcl/[OrganizedMultiPlaneSegmentation](https://jsk-docs.readthedocs.io/projects/jsk_recognition/en/latest/jsk_pcl_ros/nodes/organized_multi_plane_segmentation.html?highlight=OrganizedMultiPlaneSegmentation)
  - 1.Estimate normal us
  - 2.Conduct connected component analysis to estimate planar regions.
  - 3.Connect neighbor planes if the normal directions and the borders of the planes are near enough.
  - 4.Refine plane coefficients of connected planes based on RANSAC. If the areas of the planes after refinement are too small, they will be removed.
  - These process is implemented in one nodelet in order not to convert pointcloud between PCL and ROS.
  - 1. pcl群からconnected-component analysis(連結成分の抽出 (CCL)は，二値化された画像の連続した領域に対して各領域固
有の整数値を割り当てる処理)で平面を検出．
  - 2. 複数の平面をセグメンテーション
- jsk_pcl_utils/[PolygonMagnifier](https://jsk-docs.readthedocs.io/projects/jsk_recognition/en/latest/jsk_pcl_ros_utils/nodes/polygon_magnifier.html?highlight=PolygonMagnifier)
  - polygonsを指定した倍率で拡大する．
- jsk_pcl/[MultiPlaneExtraction](https://jsk-docs.readthedocs.io/projects/jsk_recognition/en/latest/jsk_pcl_ros/nodes/multi_plane_extraction.html?highlight=MultiPlaneExtraction)
  - 点群の高さでmaxとminを設定してその間にある点群を抽出する．
- jsk_pcl/[EuclideanClustering]() 
  - ユークリッド距離でクラスタリング
- jsk_topic_tools/[LightweightThrottle]()
  - これなんだ．．．
- jsk_pcl/[ClusterPointIndicesDecomposer]()