Welcome to the openstack_compute_evacuate wiki!
该方案支持 ceph
1、主要通过对虚机的ping 探测、计算节点的ping探测、以及分布式ceph存储侧的rbd watcher检测，三者结合，来判断是否宕机。