You can take complete guidance for writing career episode from below:

CareerEpisode1.
CE 1     Enhancing Mobile Application Security through a Threat-Driven MASVS/MSTG Client-Side Hardening Framework
CE 1.1 Introduction
This episode was a semester project that I completed during my 4th semester of my bachelor's degree program, "Bachelors of Science in Computer Science and Engineering” from “National University Gazipur, Bangladesh”. This project was accomplished by a group of three members under the kind supervision of [write Supervisor Name].
CE 1.2 Background
Mobile phones are now considered essential and important devices for banking, communication, healthcare, commerce and communication. However, owing to sensitive data, adversaries get attracted which target the client side weaknesses in mobile applications. Common problems include data storage, input handling, misconfiguration, and improper cryptography. Client-side problems remained the major issue, so for handling all these user-side problems, two references are adopted: Mobile Application Security Verification Standard (MASVS) and Mobile Security Testing Guide (MSTG). These are essential tools and guidelines for managing security objectives and conducting verification testing. 
1.2.1
My team members and I started research on various protocols and mobile security vulnerabilities to facilitate users in avoiding all kinds of scams and risks using mobile applications. The main issue under discussion in this project was to analyze whether the repositioning of MASVS and MSTG reduces the vulnerabilities at the user-end. In the initial stages, I did deep research on all the protocols and other aspects using different studies and articles. I designed a hybrid framework for evaluating and integrating models based on thread modeling, automatic and manual testing, network hardening, and supply chain assurance. 
1.2.2
The initial step was to evaluate the model consisting of three steps along with consistency of tools and inputs for ensuring results. I provided empirical evidence for the effectiveness of MASVS, MSTG verification, a reusable framework, and various threat-driven approaches. These were essential tools and protocols for practitioners to obtain improvements. The three main steps that I followed through the entire research are: coupling of threat-modeling with MASVS selection for identifying and prioritizing high flows of risks, evaluating and analyzing the combined effect of static, dynamic, and interactive testing for detection of performance and false negatives based on targeted manual analysis, and most important was to investigate the reduction in recurring defect classes with cryptographic hardening and secure coding program. 
1.2.3
The whole research theme was discussed with our supervisor, and he guided us with a minor variation in the framework analysis for more robust and flexible results. I studied more and more protocols for understanding the continuous monitoring of dependencies, SDKs, and transitive risks affecting the vulnerability outcomes; secondly, it was important to investigate the essential impacts of the framework on assurance metrics like satisfaction rate, test coverage ratio, mean time, along with technical outcomes of enforcement levels, exploit feasibility, and transport enforcement levels. The whole analysis process was divided equally among team members, as shown in Figure 1.


Figure 1: Task distribution flowchart
CE 1.3 Personal Engineering Activity
CE 1.3.1
My first step was to define the guiding principles for analyzing and stimulating the static MASVS and MSTG to dynamic models for investigating risk management. I formulated these as: risk centricity (assurance start when threat modeling is explicitly designed), evidence mapping (every claim is traceable from threat till result), continuity (continuous monitoring), standard alignment (controls adhere to recognize crytography)and reproducibility (methods, datasets and metrics). 
CE 1.3.2
The most crucial phase was design time threat modeling.  I started the design procedure by listing the data assets, third party SDKs, external libraries, trust boundaries, and platform privileges. After that, I applied the STRIDE method for tailoring background services, inter-app communication, and keystore usage. I investigated each threat for likelihood and impact while accounting for platform mitigation such as secure enclaves, modern runtime permissions, and backed key stores. I mapped the high-risk parameters to OWASP MASVS, being paired with MSTG test cases. As a result of these, the procedure produced threat diagrams integrated with owners and generated traceability matrices linked with threat control and acceptance criteria. 
CE 1.3.3
In case of hybrid testing pipeline, I integrated automated breadth with manual depth. I used static application security testing (SAST) for detection of insecure APIs, software composition analysis for third-party components and known vulnerabilities, and, finally, for uncovering runtime issues, I employed dynamic application testing with interactive application security. I triggered automated results in order to remove false positives. I performed MSTG-guided manual testing on cases extracted from TCT matrix, authentication flows, privacy leakage and cryptographic usage. 
CE 1.3.4
I implemented the hardening components of the framework. I used MASVS requirements while developing secure coding program with rules i.e., no custom cryptography and secure WebView configuration. I also configured App Transport Security (iOS) and network security config (Android) to enforce HTTP only communication with stronger cipher suites. I generated CycloneDX/SPDX SBOMs for every build and linked with the vulnerability advisories to ensure supply chain assurance. 
CE 1.3.5
In order to evaluate the developed framework, I defined the metrics that are provided in Table 1. I compared pre and post-adoption releases (R1-R3 before adoption, R4-R8 after adoption),  using the Wilcoxon signed rank test. I reported the Hodges Lehmann median difference with 95% confidence intervals along side the p values, with Holm adjustments for various values. 
Table 1: Evaluation metrics and definitions


 CE 1.3.6
The control satisfaction rate as depicted in figure 3 steadily rose from 0.62 in R1 to 0.90 in R8. I have achieved it by incorporating control check in the C1 pipeline as build gates and policy-as-code. Formally, CSR is the ratio of MASVS controls that fully fulfilled the control needed for app target verification level. 



















Figure 2. Control Satisfaction rate (CSR) across releases
CE 1.3.7
The test coverage ratio as depicted in figure 3 inclined from 0.46 to 0.88 across the 8 releases. TCR is actually the share of applicable MASTG tests that are executed and summed across all MASTG families. I also observed that higher coverage does not equal risk elimination. Hence it should be coupled with competitive test design. I also observed that mean time to remediate as shown in figure 4 dropped from approximately 21 days in R1 to 7 days in R8. MTTR in the figure 4 is mean interval between detection and shipped fix for every defect and downward trend means lower exposures for intruders. 


Figure 3: Test Coverage Ratio (TCR) across releases

Figure 4: Mean Time to Remediate (MTTR) across releases
CE 1.3.8
I also observed that true positive rate of the automated tooling (as shown in figure 5), increased from 0.55 before adoption to 0.72 after. TPR is actually the fraction of real vulnerabilities which the pipeline correctly confirms. I also observed that integrity signal coverage as shown in figure 6 rose from 0.18  to 0.80. It is actually the proportion of user sessions gated by device attestation. When it value is increased that means more uncertified devices were blocked. I observed that SBOM drift index as depicted in figure 8, declined from 14-15 dependencies per release before adoption to 9 at R4 and 6 by R8. The lower value indicates lesser unreviewed upgrades and more stable system.

Figure 5. True positive rate (TPR) before and after adoption


Figure 6. Integrity signal coverage (ISC) across releases


Figure 7. SBOM drift index




CE 1.3.9
I have faced several challenges while implementing this project. The threat modeling introduced subjectivity as facilitators can overlook high risk flows. I cater this by STRIDE technique, and periodic model reviews. The systematic coordination and teamwork also helped me a lot in the successful implementation and completion of the project with optimal results. I supported my team members in project writing by assisting them with literature reviews and technical information. I also supported another team member in designing and preparing a project presentation by utilizing my effective communication and presentation skills. Furthermore, we conducted regular meetings with the supervisor and strictly followed all the scheduled meetings and project reviews.
CE 1.4 Summary
In this project I implemented and evaluated threat driven assurance framework which structured OWASP MASVS/MSTG from static checklists into risk centric engineering instruments. This project is really a valuable framework for developing skills and expertise in the field of mobile communication, secure software engineering, and automatic system development. This project enhanced my teamwork abilities, communication, and technical skills. The successful completion of this project demonstrated my ability to transform theoretical knowledge into functional engineering implementation and remarkably contributed to professional development for further enhancing my upcoming future engineering challenges. Our supervisor guided us at every step and suggested incorporating important parameters for more precise vulnerability detection automatically, along with deeper transparency in the supply chain, user-centered attestation and validation across other application domains.

CareerEpisode2. 
CE 2 Design and Evaluation of an Integrated Network Monitoring and Alert Platform: Adaptive Baselining and Topology Aware Unified System
CE 2.1   Introduction
This episode is about the project undertaken in the 5th semesters of my "Bachelor of Science in Computer Science and Engineering" from "National University, Gazipur, Bangladesh". A group of four members worked on this project under the kind supervision of Mr. write supervisor name
CE 2.2   Background
There is a rapid increase in the number of enterprises and service-provider networks offering a large number of supporting services demanding high performance evaluation and increased fault resolution. The conventional methods offered large volumes of raw telemetry based on little context. However, it can cause false alarms, missed anomalies and late response. Thus with the usage of latest algorithms and mechanisms, modern network monitoring platform can be designed to meet the latest needs.
2.2.1
As the main aim of this project was to design and evaluate network monitoring system. Operators faced numerous challenges owing to fragmented telemetry, overloading and critical traffic. Hence my aim was the collection of unified data, visualization and analysis of the system.
I along with the team members read various IEEE research papers and other well established protocols. The basic aim was to identify the baseline and apply technique that can reduce false positives. I studied in depth to ensure scalability, reproducibility and effectiveness of the proposed system. The things required were to develop a platform based on statistical modelling, analyzing the alarm lifecycle and network reliability based on operational decision.
2.2.2
I did a deep literature review to understand all the small aspects of this project, including adaptive baselining, topology-aware alarm correlation, and the integrated interface and detection design. So it was critical to address the gap by presenting a novel method for improving the shortcomings in the traditional methods. 
I discussed the whole idea with the supervisor; he guided us with minor variations to get the best optimal results. My idea addressed the literature gap with the identification of monitoring, detection, correlation, and forecasting platforms. The correlation between all these parameters assisted in enhancing performance, scalability, quality of service, and decision-making power. I was a team member, and I distributed the entire task equally among the team members. The flow chart is shown in Figure 1.

Figure 1: Distribution of Task
CE 2.3   Personal Engineering Activity
CE 2.3.1

For the project, I was responsible for the entire implementation, design, and integrated system for a monitoring and alert platform. My main aim was to address all the issues in larger networks of receiving so many scams and fake alarms from the operators. Then it was complex to detect the real fault and fix it quickly. I divided the hierarchy of the tasks for getting optimal results: analysis of requirements, system architecture, development of the algorithm, implementation, testing, and finally the critical evaluation phase along with comparison analysis
In the initial phase, I reviewed various protocols such as Simple Network Management Protocol (SNMP), Internet Control Message Protocol (ICMP) etc. I selected well established techniques owing to the reason of the verification and inspection. I identified that fixed threshold could ignore many unusual changes as they are below their configured limits. Another problem is one upstream failure can cause many dependent alarms to turn on. Therefore, I designed a modular system that separated storage, statistical analysis, alarm processing and presentation visualization. I developed a consistent device identifiers, metrics names and timestamps that assisted me to associate with same network entities. 
I developed a network environment that represented 54 devices and 132 monitored interfaces across five sites. The first seven days were kept for baseline initialization and evaluation was performed in the remaining days. I divided the injected fault behavior into seven categories as processor overload, interface flapping, device outage, increase latency, memory leakage, packet-loss bursts and traffic volume spikes. Figure 2 represent the event count and duration and in figure 3, distributions are depicted. 


Figure 2: Fault Catalogue

Figure 3: Ground truth fault 
CE 2.3.2
I implemented various approaches using recall, precision, F1 score, false alarm per day, and mean detection delay. Figure 4  and 5 depicted that high detection rate did not essentially mean useful monitoring result owing to the false alarm generated by few devices. The Holt-Winters technique with Brutlag bands detected 98 of 109 metric faults, which gives the F1 score of 58.3% and recall of 89.9%. 

Results and Evaluation

Figure 4: Overall detector performance

Figure 5: Detector comparison
CE 2.3.3
I also analyzed either false alarms were influenced by the expected operating baseline. I compare Frozen seasonal profile, rolling seven day median profile and recursively updated Holt-Winters baseline. Figure 6 depicted that while using adaptive approach generally produced low false alarm burden in this baseline experiment. 
I implemented Holt-Winters smoothing for representing the level, trend and daily seasonal behavior of the monitored measurements. I combined the forecast with the Brutlag deviation bands so that the acceptable range could change with the variability of the measurements. Figure 7 showed the observed interface utilization, forecast, deviation band and injected traffic anomaly. I examined the relationship between the injected interval and detector response to determine either the method distinguished unusual traffic from recurring daily peaks. Further, I have also used cumulative sum (CUSUM) monitoring to accumulate evidence of sustained deviation. Figure 8, shows the increasing memory utilization during the injected leak and corresponding CUSUM response. I compared that behavior with the seasonal detector to understand their complementary strengths. The analysis showed that techniques suitable for the sudden traffic changes might not be sufficient for slowly developing resource problem. 
I have also developed alarm processing sequence for preventing any abnormal sample to become a notification. I integrated hysteresis, dwell filtering etc as depicted in figure 9. I successfully reduced 9405 raw excursions to 265 events representing approximately 81:1 reduction between raw excursion and final incidents. 
I used topology analysis for identifying devices whose failure could disconnect other parts of the monitored network. Figure 10, ranks these single points of failure by the number of devices which could be isolated from the management station. I analyzed and used this information to explain why downstream alarms should be associated with the upstream failure.

Figure 6: False-alarm load under three baseline constructions

Figure 7: Holt-Winters baseline with Brutlag confidence bands 

Figure 8: CUSUM detecting a slow memory leak 

Figure 9: Six stage alert suppression pipeline.



Figure 10: Single points of failure ranked by blast radius.

CE 2.3.4
The entire project helped me to design the complex and challenging structure using system design, statistical modeling, experimental analysis, and software simulation and implementation. I made several trade-offs between detection networks and real-time scenarios to achieve optimal results and efficiency. Overall, this project empowered my skills in system design and in translating operational problems into practical real solutions using engineering concepts and knowledge. I documented the entire project in a well-written report and assisted my team member with my strong communication skills. Our supervisor appreciated us with good remarks and guidance for presenting this idea on a large scale with little variation and modification. This was an excellent experience of putting knowledge into practical implementation that enhanced my vision in the engineering field.
CE 2.4    Summary
In this project I developed integrated network monitoring and alert platform. I combined adaptive baseline, topology aware alarm correlation and multi stage suppression pipeline. The major advantage of my research include high accuracy and low noise monitoring  for large systems. This research covered full engineering cycle, spanning from requirement analysis, modular architecture  and algorithm development.  This was a greater milestone in my engineering career, as I sought practical knowledge in the fields of engineering design experimentation, critical thinking, data modeling, and how to present solutions for scalable monitoring. Moreover, this project demonstrated my skills in statistical analysis, network techniques, and various other interface designs that are crucial for computer network operations. 
Career Episode 3.
CE 3   Methods for Improving Network and Storage Performance in Virtualized Systems
CE 3.1 Introduction
This episode is based on my final year project undertaken in the 7th and 8th semester of my bachelor “Degree of Computer Science and Engineering” from National University, Gazipur Bangladesh. This project was a collaborative effort of three members conducted under the guidance of [write name].
CE 3.2 Background
Rapid increase in big data and cloud computing has made virtualization systems and techniques a key component of data centers. The technique of virtualization has brought a great impact on optimal utilization of resources, which has reduced energy consumption and overall space limitations. Also, the latest and flexible technology has some drawbacks, including performance reduction, especially in case of high workloads require high network connections and high I/O storage. 
3.2.1
The goal of this research was to identify the main drawbacks causing a reduction in I/O performance and to put forward some novel solutions to enhance the virtual systems. I also focused on enhancing network and storage parameters for virtualized systems in comparison with non-virtual systems to make them more feasible for storage devices in virtualized networks. I, along with my team members, did deep research on virtual systems and different methods that would help to improve the efficiency.
3.2.2
There were many methods and parameters that were crucial for enhancing the efficiency of the virtual systems. The initial step was to put forward the I/O virtualization network based on para-virtual library. The next major issue was to overcome the bypassing of I/O storage devices as virtual disk is provided as an image file. For resolving and supporting the virtual disks, I did the deep research over many methods for virtual disk issue and finally I presented the idea of SSD caching scheme. The whole idea was discussed with the supervisor, including each small detail and conceptual work. The task distribution among the team members is shown in Figure 1. 

Figure 1: Task Distribution Flowchart
CE 3.3 Personal Engineering Activity
3.3.1
I started the work by tracing the way, guest application network request should reach the physical interface.  I compared emulated, paravirtualized and hardware assisted I/O techniques to identify repeated protocol processing and notification costs. I used throughput, request-response latency and processing overhead as separate evaluation measures as improvement in single parameter did not confirm for others.
I designed the architecture of vNexQ communication around a para-virtual socket library in the guest. Also the matching service inside the host device emulation service as depicted in Figure 2. As soon as guest application issue a supported  socket operation, the para-virtual socket library that is assisted with helper driver, captured that call and represent it as a intermediate request. The request queue has a requests that are held in a shared memory region which the hypervisor established. The host service dequeue the requests and replayed them on the host network stack and ethernet driver that handle TCP/IP processing. 


Figure 2: Architecture of vNexQ between guest socket library and host service
I implemented interrupt-based waiting and adaptive switching mode for handling various traffic patterns. Interrupt based waiting introduce notification and scheduling delay. Therefore I used switching mode which adapts to the traffic patterns for balancing effects. Figure 3, represents the switching mode retained lower latency than interrupt based waiting in UDP request response test.

Figure 3. UDP request response latency under interrupt and switching modes
I tested sustained transfer performance with Netperf TCP-stream and response delay with UDP request response. I compared the baseline and affinity adjusted baseline with other evaluated configurations. I observed the absolute and normalized measurements as depicted in Figure 4. TCP throughput increased from approximately 3.12 Gb/s for the baseline to 5.4 Gb/s for vNexQ. 

Figure 4. TCP throughput and Apache Bench performance 
I examined the server and client results in Figure 4 separately from the throughput measurements. I observed UDP latency reduction of approximately 37.9% relative to the baseline. 
I isolated the design features which contributed to the gain by disabling the hybrid address space. Figure 5 shown that by removing individual features result in reduced throughput. The VM exits comparison also assisted me to know the affinity effect. 

Figure 5. Feature removal throughput tests and comparison of virtual machine exits
For the storage subsystem, I designed the arrangement as depicted in figure 6. The I/O monitor identified request characteristics, page mapper located data and the cache management function controlled allocation and replacement. I separated the HDD path for cold reads and asynchronous writes from the SSD path for hot reads and synchronous writes. It allowed me to larger backing storage capacity with smaller SSD cache. 
I evaluated sequential and random read/write behavior using the HDD backend image, SSD backend image and sequential virtual disk configurations. Figure 6 depicted initial access from access after data have been cached, allowing me to interrupt cold read behavior and the benefits of cache residency separately. 

Figure 6. Synthetic read and write throughput during initial access and after cache population

3.3.2
I prepared all the technical explanations and comparative results and discussed with my group members and supervisor. I also assisted my team members in compiling the project report. This had polished my written and technical skills and assisted me to contribute in multidisciplinary teams for ensuring novel ideas and solutions to complex engineering problems. I maintained all the professional standards during technical writing and meetings with the supervisor. I assisted my team members with prior research based on my deep literature studies and proper citations in document writing. I revised the report many times to remove any kind of ambiguity and include proper references from the articles. 
CE 3.4 Summary
This final year addressed the I/O performance gap between the native and virtualized systems on both storage and network paths. The main advantage of this research is that, it delivered near native network along with fully software based and scalable. The task accomplished  in this project covered full design cycle, para virtual and hardware assisted I/O, developing guest socket library, handling notification through interrupt based waiting and designed the hybrid HDD/SDD storage path. Throughout this research, I coordinated with my supervisor and team. I always validated each design decision against measured results. I followed all university procedures for thesis writing and cited all the work. 
