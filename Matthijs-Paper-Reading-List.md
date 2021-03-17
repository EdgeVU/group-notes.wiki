## Table of Contents
- [Edge Resource Management](#edge-resource-management)
- [Related Reference Architectures](#related-reference-architectures)
- [Academic Resource Management Systems](#academic-resource-management-systems)
- [Commercial Resource Management Systems](#commercial-resource-management-systems)
- [Interesting Applications](#interesting-applications)
- [Mobile Cloud Computing (MCC)](#mobile-cloud-computing--mcc-)
- [Mobile Edge Computing (MEC)](#mobile-edge-computing--mec-)
- [Network Slicing](#network-slicing)
- [Component Specific Systems](#component-specific-systems)

### Edge Resource Management
General information on the edge, edge resources and edge resource management.
* Hong, C. H., & Varghese, B. (2019). Resource management in fog/edge computing: a survey on architectures, infrastructure, and algorithms. ACM Computing Surveys (CSUR), 52(5), 1-37. https://dl-acm-org.vu-nl.idm.oclc.org/doi/10.1145/3326066
* Linux Foundation (2021). State of the Edge 2021. https://project.linuxfoundation.org/hubfs/LF%20Edge/StateoftheEdgeReport_2021.pdf and presentation https://www.lfedge.org/wp-content/uploads/2021/03/LF-Edge-web-mar2021.pdf 
* Wang, J., Feng, Z., George, S., Iyengar, R., Pillai, P., & Satyanarayanan, M. (2019, November). Towards scalable edge-native applications. In Proceedings of the 4th ACM/IEEE Symposium on Edge Computing (pp. 152-165). https://dl-acm-org.vu-nl.idm.oclc.org/doi/10.1145/3318216.3363308 
* Satyanarayanan, M., Gao, W., & Lucia, B. (2019, February). The computing landscape of the 21st century. In Proceedings of the 20th International Workshop on Mobile Computing Systems and Applications (pp. 45-50). https://dl-acm-org.vu-nl.idm.oclc.org/doi/10.1145/3301293.3302357 

### Related Reference Architectures
The 'competition', prior work on reference architectures in the same field.
* Van Eyk, E., Grohmann, J., Eismann, S., Bauer, A., Versluis, L., Toader, L., ... & Iosup, A. (2019). The SPEC-RG reference architecture for faas: From microservices and containers to serverless platforms. IEEE Internet Computing, 23(6), 7-18. https://atlarge-research.com/pdfs/spec-rg-referece-architecture-for-faas-2019.pdf 
* Liu, F., Tong, J., Mao, J., Bohn, R., Messina, J., Badger, L., & Leaf, D. (2011). NIST cloud computing reference architecture. NIST special publication, 500(2011), 1-28. http://www.mofa-easj.dk/docs/cods/docs/NIST_Cloud_Computing_Reference_Architecture.pdf 
* Willner, A., & Gowtham, V. (2020). Toward a Reference Architecture Model for Industrial Edge Computing. IEEE Communications Standards Magazine, 4(4), 42-48. https://arxiv.org/pdf/2008.04164.pdf 
* OpenFog Reference Architecture for Fog Computing (adopted as an official standard by the IEEE, resulting in standard IEEE 1934). http://site.ieee.org/denver-com/files/2017/06/OpenFog_Reference_Architecture_2_09_17-FINAL-1.pdf 
* ETSI, M. (2016). Mobile Edge Computing (MEC); Framework and Reference Architecture GS MEC 003 V1. 1.1. https://www.etsi.org/deliver/etsi_gs/MEC/001_099/003/01.01.01_60/gs_MEC003v010101p.pdf
* OpenNebula (2021). Edge Cloud Architecture - White Paper. https://support.opennebula.pro/hc/en-us/articles/360050302811 and https://support.opennebula.pro/hc/en-us/articles/360050159871 and https://link-springer-com.vu-nl.idm.oclc.org/article/10.1007/s10723-021-09545-3

### Academic Resource Management Systems
Systems that need to be mapped onto our architecture.
* Wang, N., Varghese, B., Matthaiou, M., & Nikolopoulos, D. S. (2017). ENORM: A framework for edge node resource management. IEEE transactions on services computing. https://arxiv.org/pdf/1709.04061.pdf 
* Zhang, Q., Zhang, Q., Shi, W., & Zhong, H. (2018). Firework: Data processing and sharing for hybrid cloud-edge analytics. IEEE Transactions on Parallel and Distributed Systems, 29(9), 2004-2017. https://par.nsf.gov/servlets/purl/10077210 
* Liu, P., Willis, D., & Banerjee, S. (2016, October). Paradrop: Enabling lightweight multi-tenancy at the network’s extreme edge. In 2016 IEEE/ACM Symposium on Edge Computing (SEC) (pp. 1-13). IEEE. https://par.nsf.gov/servlets/purl/10067801 

### Commercial Resource Management Systems
Systems that need to be mapped onto our architecture. Some of these systems may not have any explanation or source code.
* AWS Greengrass. https://aws.amazon.com/greengrass/
* Google Cloud IoT Core. https://cloud.google.com/iot-core
* Microsoft Azure IoT. https://azure.microsoft.com/en-us/services/iot-hub/ 
* IBM Watson IoT. https://www.ibm.com/cloud/watson-iot-platform 
* Alibaba Link IoT Edge. https://www.alibabacloud.com/product/linkiotedge 
* LFEdge EdgeXFoundry. https://www.lfedge.org/projects/edgexfoundry/ 
* LFEdge Akraino. https://www.lfedge.org/projects/akraino/ 
* Xiong, Y., Sun, Y., Xing, L., & Huang, Y. (2018, October). Extend cloud to edge with kubeedge. In 2018 IEEE/ACM Symposium on Edge Computing (SEC) (pp. 373-377). IEEE. https://acm-ieee-sec.org/2018/pdfs/SEC2018-5cLAs0rQH8wBym0gnRmRKv/5ZjYOIzvugB9geU0moDCYi/4QFQJTAEEuxp945BKw68sQ.pdf and https://kubeedge.io/en/docs/kubeedge/. KubeEdge is part of Akraino.

### Interesting Applications
Applications that for which we may want to design an edge reference architecture.
* Xiong, Z., Feng, S., Wang, W., Niyato, D., Wang, P., & Han, Z. (2018). Cloud/fog computing resource management and pricing for blockchain networks. IEEE Internet of Things Journal, 6(3), 4585-4600. https://arxiv.org/pdf/1710.01567.pdf
* George, S., Eiszler, T., Iyengar, R., Turki, H., Feng, Z., Wang, J., ... & Satyanarayanan, M. (2020). OpenRTiST: End-to-End Benchmarking for Edge Computing. IEEE Pervasive Computing, 19(4), 10-18. http://elijah.cs.cmu.edu/DOCS/george2020-openrtist.pdf
* Hu, Z., Shvo, M., Jepson, A., & Mohomed, I. (2020). Interactive Planning-based Cognitive Assistance on the Edge. In 3rd {USENIX} Workshop on Hot Topics in Edge Computing (HotEdge 20). https://www.usenix.org/conference/hotedge20/presentation/hu 

### Mobile Cloud Computing (MCC)
Using the cloud as an offload target for mobile nodes.
* Akherfi, K., Gerndt, M., & Harroud, H. (2018). Mobile cloud computing for computation offloading: Issues and challenges. Applied computing and informatics, 14(1), 1-16. https://www-sciencedirect-com.vu-nl.idm.oclc.org/science/article/pii/S2210832716300400
* Zhou, B., & Buyya, R. (2018). Augmentation techniques for mobile cloud computing: A taxonomy, survey, and future directions. ACM Computing Surveys (CSUR), 51(1), 1-38. https://dl-acm-org.vu-nl.idm.oclc.org/doi/pdf/10.1145/3152397
* Noor, T. H., Zeadally, S., Alfazi, A., & Sheng, Q. Z. (2018). Mobile cloud computing: Challenges and future research directions. Journal of Network and Computer Applications, 115, 70-85. https://www-sciencedirect-com.vu-nl.idm.oclc.org/science/article/pii/S1084804518301504

OR: Using a collection of nearby mobile nodes to make a cloud of mobile nodes. This is something completely different than the previous definition of mobile cloud, but people use the same name.
* Zhou, A., Wang, S., Li, J., Sun, Q., & Yang, F. (2016). Optimal mobile device selection for mobile cloud service providing. The Journal of Supercomputing, 72(8), 3222-3235. https://link-springer-com.vu-nl.idm.oclc.org/article/10.1007/s11227-016-1704-0
* Fernando, N., Loke, S. W., & Rahayu, W. (2016). Computing with nearby mobile devices: a work sharing algorithm for mobile edge-clouds. IEEE Transactions on Cloud Computing, 7(2), 329-343. https://www.researchgate.net/profile/Seng-Loke/publication/301719756_Computing_with_Nearby_Mobile_Devices_A_Work_Sharing_Algorithm_for_Mobile_Edge-Clouds

### Mobile Edge Computing (MEC)
Uses the edge computing 'mobile node - edge node - cloud' model, but focused on network providers: Edge nodes are directly connected to networking infrastructure, most notably 5g antennas. So: Note that MEC and edge computing are closely related, but not necessarily the same thing.
* Pham, Q. V., Fang, F., Ha, V. N., Piran, M. J., Le, M., Le, L. B., ... & Ding, Z. (2020). A survey of multi-access edge computing in 5G and beyond: Fundamentals, technology integration, and state-of-the-art. IEEE Access, 8, 116974-117017. https://ieeexplore-ieee-org.vu-nl.idm.oclc.org/stamp/stamp.jsp?arnumber=9113305

### Network Slicing
Network slicing is a virtualization technique where the network gets divided into multiple, isolated sub-networks. These sub-networks can spawn the entire multi-tier edge ecosystem. This can be used to not only efficiently manage mobile / edge nodes, but also the network that connects them.
* Barakabitze, A. A., Ahmad, A., Mijumbi, R., & Hines, A. (2020). 5G network slicing using SDN and NFV: A survey of taxonomy, architectures and future challenges. Computer Networks, 167, 106984. https://www-sciencedirect-com.vu-nl.idm.oclc.org/science/article/pii/S1389128619304773
* D'Oro, S., Bonati, L., Restuccia, F., Polese, M., Zorzi, M., & Melodia, T. (2020, October). Sl-EDGE: Network slicing at the edge. In Proceedings of the Twenty-First International Symposium on Theory, Algorithmic Foundations, and Protocol Design for Mobile Networks and Mobile Computing (pp. 1-10). https://dl-acm-org.vu-nl.idm.oclc.org/doi/abs/10.1145/3397166.3409133

## Component Specific Systems
Systems that focus on 1 resource of a system, or multiple systems
* _[Edge Storage]_ Liu, J., Curry, M. L., Maltzahn, C., & Kufeldt, P. (2020). Scale-out Edge Storage Systems with Embedded Storage Nodes to Get Better Availability and Cost-Efficiency At the Same Time. In 3rd {USENIX} Workshop on Hot Topics in Edge Computing (HotEdge 20). https://www.usenix.org/system/files/hotedge20_paper_liu_jianshen.pdf
* _[Mobile Networking]_ Lu, T., Xia, W., Zou, X., & Xia, Q. (2020). Adaptively Compressing IoT Data on the Resource-constrained Edge. In 3rd {USENIX} Workshop on Hot Topics in Edge Computing (HotEdge 20). https://www.usenix.org/system/files/hotedge20_paper_lu.pdf