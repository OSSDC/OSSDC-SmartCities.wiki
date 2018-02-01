- **Slack:** We invite everyone to join the conversation and participate in OSSDC Slack team 
If you have not registered yet on OSSDC Slack, here you can get an invitation to join the team: [OSSDC Slack](http://join.ossdc.org)
- **Meeting:** a recurring weekly virtual meeting (voice, video, screen sharing) on every Sunday at 8AM EST (1PM GMT). 

| Time (Eastern Time)      | Topic                     | Details  |
| :------------------------ |:-------------------------:| :---------------------------:|
| **Jan 21, 2018 8:00 AM** | **SmartCities**            | [[...]](#smartcities)        |
| **Feb 4, 2018 8:00 AM**  | **SmartCities's Demos**    | [[...]](#demos)              |
| Feb 11, 2018 8:00 AM |
| Feb 18, 2018 8:00 AM |
| Feb 25, 2018 8:00 AM |
| Mar 4, 2018 8:00 AM  |
| Mar 11, 2018 8:00 AM |
| Mar 18, 2018 8:00 AM |
| Mar 25, 2018 8:00 AM |
| Apr 1, 2018 8:00 AM  |
| Apr 8, 2018 8:00 AM  |
| Apr 15, 2018 8:00 AM |
| Apr 22, 2018 8:00 AM |
| Apr 29, 2018 8:00 AM |
| May 6, 2018 8:00 AM  |
| May 13, 2018 8:00 AM |
| May 20, 2018 8:00 AM |
| May 27, 2018 8:00 AM |
| Jun 3, 2018 8:00 AM  |
| Jun 10, 2018 8:00 AM |
| Jun 17, 2018 8:00 AM |
| Jun 24, 2018 8:00 AM |
| Jul 1, 2018 8:00 AM  |
| Jul 8, 2018 8:00 AM  |
| Jul 15, 2018 8:00 AM |
| Jul 22, 2018 8:00 AM |
| Jul 29, 2018 8:00 AM |
| Aug 5, 2018 8:00 AM  |
| Aug 12, 2018 8:00 AM |
| Aug 19, 2018 8:00 AM |
| Aug 26, 2018 8:00 AM |
| Sep 2, 2018 8:00 AM  |
| Sep 9, 2018 8:00 AM  |
| Sep 16, 2018 8:00 AM |
| Sep 23, 2018 8:00 AM |
| Sep 30, 2018 8:00 AM |
| Oct 7, 2018 8:00 AM  |
| Oct 14, 2018 8:00 AM |
| Oct 21, 2018 8:00 AM |
| Oct 28, 2018 8:00 AM |
| Nov 4, 2018 8:00 AM  |
| Nov 11, 2018 8:00 AM |
| Nov 18, 2018 8:00 AM |
| Nov 25, 2018 8:00 AM |
| Dec 2, 2018 8:00 AM  |
| Dec 9, 2018 8:00 AM  |
| Dec 16, 2018 8:00 AM |
| Dec 23, 2018 8:00 AM |
| Dec 30, 2018 8:00 AM |

## SmartCities
For this weekend we are looking at:
- **#6-mvp-smart-cities** initial endeavours
- How we could use:
  - [Minecraft](https://minecraft.net) (to make kids aware of this), 
  - [Carla Simulator](https://github.com/carla-simulator/carla)
  - [TrueVision](https://www.truevision.ai/)

  to build 3D maps of our cities and then feed real data in these maps, simulate different scenarios, and help improve the infrastructure of smart cities.
- As part of this we'll need **#3-mvp-smart-camera** to collect datasets and real-time data, with improved localization (GPS + IMU + Camera  and Lidar where possible), so traffic sign detection would be a good start, if possible on Android devices (they are cheap and have good GPS + IMU + Camera), that way we get more people to provide data.

## Demos
For this weekend we let focus on 4 demos:
- object detection SSD, extend the one I have to traffic signs and lights detection
- mono/stereo depth CNN based, SfMlearner
- SLAM CNN based, CNN-SLAM
- LKAS CNN based
running them on [Colaboratory](https://colab.research.google.com)