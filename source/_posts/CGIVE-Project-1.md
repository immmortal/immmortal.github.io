---
title: CGIVE Project 1 - Virtual Camera Control with the Toric Space
tags:
  - CGIVE
  - Course
  - English
categories:
	- [Course, CGIVE Course]
date: 2018-11-02 20:20:45
---

This is the first project for PKU's [CGIVE](https://computergive.github.io/)(Computer Generated Imagery and Visual Effects) course.

## Project Name: 

Virtual Camera Control with the Toric Space: Towards a Visibility-aware approach

<!-- more -->

## Project Target:

1. avoid the occlusion of the characters by the obstacles (whenever possible)

2. try to minimize the amount of change in the image space



## Project Introduction:

As is shown in the paper *"Intuitive and eﬃcient camera control with the toric space"* , with FOV and two focus positions on screen fixed, camera position and rotation can be represented with a triplet (α, θ, ϕ). 

![Toric space representation](https://i.imgur.com/Nck4m3K.png)

How changing these different parameters will effect the camera is clearly depicted in this figure.

In the given Unity Project, the parameter α is fixed. Using θ(theta) and ϕ(phi), we can easily control camera rotation around the two actors.

In the given Unity Project, an obstacle capsule is rotating around actors. Sometimes, the view from camera is occluded by the moving obstacle.

### Task1: Near camera small-sized obstacles

This task requires us to randomly ﬁnd an unoccluded view.

To achieve this, I use stochastic local search, which randomly choose θ and ϕ and then check if the new parameters would give an unoccluded view. If not, randomly choose again until find one.

To check if the view is unoccluded, we need to use Unity's `Physics.Raycast` function, which casts a ray from one point to another point against all Colliders in the scene. the function returns true if the ray intersects with a Collider. So if the two points are a camera and an actor, if `Physics.Raycast` returns true, it means that the view is occluded by the obstacle.

Besides, in every frame, we need to check if the original camera position provides an unoccluded view. If so, the camera returns its original place.

The code is shown below.

```C#
void Update()
{
    calcPosition1();//stochastic local search
    updateCameraPosition();//add Mathf.SmoothDamp to smooth the motion
}

void calcPosition1()//stochastic local search
{
    // check if the original position provides an unoccluded view. If so, go back
    if (!isOccluded(cameraOriginalPosition, actor1Position) && !isOccluded(cameraOriginalPosition, actor2Position))
    {
        phi = cameraOriginalPhi;
        theta = cameraOriginalTheta;
        return;
    }

    // check if present position provides an unoccluded view.
    while (isOccluded(cameraPosition, actor1Position) || isOccluded(cameraPosition, actor2Position))
    {
        //randomly choose phi and theta from available range.
        phi = Random.Range(0.001f, 2 * Mathf.PI);
        theta = Random.Range(0.57f, 2 * (Mathf.PI - 0.57f) - 0.57f);
        cameraPosition = GetComponent<CameraControl>().toric.computePosition(new radian2(theta), new radian(phi));//update camera position

    }
}

//Use Physics.RaycastAll to detect all colliders between two positions.
bool isOccluded(Vector3 fromPosition, Vector3 toPosition)
{
    Vector3 Direction = (toPosition - fromPosition).normalized;
    float Distance = Vector3.Distance(toPosition, fromPosition);
    RaycastHit[] listHitObj1 = Physics.RaycastAll(fromPosition, Direction, Distance);
    if (listHitObj1.Length > 0)
    {
        return true;
    }
    else return false;
}


```

And the result is Okay. The change of camera position effectively avoid the view unoccluded. 

![task1-result](https://i.imgur.com/sB45kT6.gif)

However, the change of camera position is so large and fast that the image space changes quite a lot. To minimize it, we need to find another way.



### Task2: Near actor or large-sized obstacles

This task requires us to ﬁnd an unoccluded view eﬃciently and avoid instability.

Since the obstacles is of convex shape,  we can use numerical gradient-descendent optimization to minimize camera motion.

The idea is to sample parameters near the present parameter and individually calculate the ray length inside the obstacle. The parameters that produce shortest ray length represents the direction that the ray length reduces the fastest, which means minimal camera position change and minimal image space change.

The code is shown below.

```C#
void calcPosition2()//numerical gradient-descendent optimization
{
    // check if the original position provides an unoccluded view. If so, go back;
    if (!isOccluded(cameraOriginalPosition, actor1Position) && !isOccluded(cameraOriginalPosition, actor2Position))
    {
        phi = cameraOriginalPhi;
        theta = cameraOriginalTheta;
        return;
    }
    
    
    if (isOccluded(cameraPosition, actor1Position) || isOccluded(cameraPosition, actor2Position))
    {
        //find the direction that has fastest gradient descendent.
        float bestPhi=0.0f, bestTheta=0.0f;
        double shortestOcclusionLength = double.MaxValue;

        float delta = 0.01f;//very small, enough to compute gradient.

        for (float deltaPhi = 0.1f*delta; deltaPhi <= delta; deltaPhi += 0.1f * delta)
        {
            float deltaTheta = delta - deltaPhi;
            for (int sgn1 = 1; sgn1 >= -1; sgn1 -= 2)// 1 or -1
            {
                for (int sgn2 = 1; sgn2 >= -1; sgn2 -= 2)// 1 or -1
                {
                    cameraPosition = GetComponent<CameraControl>().toric.computePosition(new radian2(GetComponent<CameraControl>().theta + sgn1 * deltaTheta), new radian(GetComponent<CameraControl>().phi + sgn2 * deltaPhi));

                    double tempLength = calcOccludedLength(cameraPosition, actor1Position) + calcOccludedLength(cameraPosition, actor2Position);//calculate ray length
                    if(tempLength<shortestOcclusionLength)//update best direction
                    {
                        shortestOcclusionLength = tempLength;
                        bestPhi = deltaPhi * sgn2;
                        bestTheta = deltaTheta * sgn1;
                    }
                }
            }
        }
        
        //move toward the direction found above
        for (int i = 1; ; i++)
        {
            if (isOccluded(cameraPosition, actor1Position) || isOccluded(cameraPosition, actor2Position ))
            {
                cameraPosition = GetComponent<CameraControl>().toric.computePosition(new radian2(GetComponent<CameraControl>().theta + bestTheta * i), new radian(GetComponent<CameraControl>().phi + bestPhi * i));
            }
            else
            {
                phi = GetComponent<CameraControl>().phi + bestPhi*i;
                theta = GetComponent<CameraControl>().theta + bestTheta*i;
                break;
            }
        }
    }
}


//calculate the ray length inside the obstacle
double calcOccludedLength(Vector3 fromPosition, Vector3 toPosition)
    {
        Vector3 Direction = (toPosition - fromPosition).normalized;
        float Distance = Vector3.Distance(toPosition, fromPosition);
        RaycastHit[] listHitObj1 = Physics.RaycastAll(fromPosition, Direction, Distance);
        if (listHitObj1.Length > 0) 
        {
            RaycastHit[] listHitObj2 = Physics.RaycastAll(toPosition, -Direction,Distance);
            if(listHitObj2.Length!=listHitObj1.Length)
            {
                return 0.0;
            }

            double distanceSum = 0.0;
            for (int i = 0; i < listHitObj1.Length; i++) 
            {
                distanceSum += Vector3.Distance(listHitObj2[listHitObj1.Length - i - 1].point, listHitObj1[i].point);
            }
            return distanceSum;
        }
        else 
        {
            return 0.0;
        }
    }

```

 And the result is good, but there is still a sudden change every time when camera goes back to original position.

![task2-result](https://i.imgur.com/c6PSmK2.gif)

### Task3 Go further

Since this tool is invented for movie making,  the sudden change should be avoided. To achieve that, I add *Mathf.SmoothDamp* to smooth the motion. 

```c#
void updateCameraPosition()//add Mathf.SmoothDamp to smooth the motion
{
    GetComponent<CameraControl>().phi = Mathf.SmoothDamp(GetComponent<CameraControl>().phi, phi, ref velocity.x, smoothTime);
    GetComponent<CameraControl>().theta = Mathf.SmoothDamp(GetComponent<CameraControl>().theta, theta, ref velocity.y, smoothTime);
}
```

And the result is better.
![task3-result](https://i.imgur.com/aZXciTF.gif)