# NCKU DAA Undergraduate System Implementation Course Syllabus

This course holds for two semesters, The final goal for this course is to develop an UAV computer vision aided automatic landing system and performs sequential landing with multiple UAVs.

Befor the class, you need to know or done:
1. Programming Languages, i.e. C++, Python ... etc.
2. Install an Ubuntu Operating System in a laptop.
3. How to use [Github](https://github.com/).
 [Git 新手入門教學](https://kopu.chat/2017/01/18/git%E6%96%B0%E6%89%8B%E5%85%A5%E9%96%80%E6%95%99%E5%AD%B8-part-1/)
4. Learn how to fly an RC Plane.

## First Semester
In the fisrt semester, hardware implementation for UAV auto takeoff and landing with Pixhawk flight controller must be accomplished. A simulation environment combined Ardupilot Software in the Loop (SITL) with Gazebo will also be built up for more advanced function dvelopment later.

Near the end of the semester, Robot Operating System (ROS) will be introduced to help connecting to the high-level functions i.e. camera lane detection, with Pixhawk flight controller.



```graphviz
digraph fig1{
        
        nodesep=1.0
        subgraph cluster_software{
            label= "Software"
        
            node [color=Red,fontname=Courier,shape=box]
            SW1 [label="Install Ubuntu"]
            SW2 [label="Ardupilot SITL \n& Gazebo\n "]
            SW3 [label="Connect STIL to GCS \n"]
            SW4 [label="Fly the plane \n in Gazebo w/ SITL "]
            SW5 [label="Auto takeoff auto landing \n (ATAL) w/ SITL in Gazebo "]
            SW1->SW2->SW3->SW4->SW5
        
        }
        
        subgraph cluster_hardware{
            label=" Hardware"
        
            node [color=Blue,fontname=Courier,shape=box]
            HD1 [label="Learn flying RC planes \n in simulator\n"]
            HD2 [label="Fly Skysurfer"]
            HD3 [label="Fly skysurfer w/ Pixhawk"]
            HD4 [label="Setup hareware for ATAL"]
            HD5 [label="ATAL Experiment"]
            HD1->HD2->HD3->HD4
            
        }
        SW5,HD4->HD5
        
           
        
}
```

```graphviz
digraph fig2{
    nodesep=1.0
    subgraph cluster_ROS{
    label ="Robot Operating System"
    node [color=Tan, fontname=Courier, shape=box]
    
    RO [label="Install ROS & \n ROS tutorial "]
    RO2 [label="Connect ROS,\n Ardupilot SITL \n & Gazebo"]
    RO3 [label="OpenCV lane detection"]
    
    RO->RO2->RO3
    }
    
    subgraph cluster_ODROID{
    label =" Embedded System"
    node [color=Green, fontname=Courier, shape=box]
    
    OD1 [label="Setup Ubuntu and ROS\n on Odroid"]
    
    }
    
    
}


```

## Score
