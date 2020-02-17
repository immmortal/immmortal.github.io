---
title: CGIVE Project 2 - Ray Tracing Rendering
date: 2018-12-18 20:20:45
tags: 
	- CGIVE
	- Course
	- English
categories: 
	- [Course, CGIVE Course]
---

This is the second project for PKU's [CGIVE](https://computergive.github.io/)(Computer Generated Imagery and Visual Effects) course.

## Project Name: 

Ray Tracing Rendering

<!-- more -->

## Project Target: 

1. Understand and practice the main elements of a ray tracing engine
2. Implement an acceleration structure for the ray/scene intersection calculation
3. Manage textures

## Project Introduction:

We have learned how to calculate overall illumination in class by combining ambient, diffuse, and specular illumination as is shown below.

![1](https://i.imgur.com/Rdn9gye.png)


And the project is to implement it using ray tracing engine. First we are asked to finish basic ray tracing algorithm.

## Task 1 : Basic Ray tracing Realization

There are several instructions shown below.

#### 1) initialize the project with the Cornell box scene initDiﬀuse (see main.cpp)

#### 2) implement sendRay() so it returns the diﬀuse color of the intersected triangle

In the ray tracing method of rendering, every pixel is sampled from the scene by one or more rays emitted from camera. My intuition is to detect the intersected object of every ray. The code is shown below.

```c++
RGBColor sendRay(Ray const & ray, int depth, int maxDepth, int diffuseSamples, int specularSamples)
{
    RGBColor result(0.0, 0.0, 0.0);
    CastedRay castedRay(ray);

    RGBColor temp_diffuse;
    for (auto it= m_geometries.begin(); it!=m_geometries.end(); it++)
    {
        std::deque<Triangle> triangles = m_geometries_itor->second.getTriangles();
        for (auto jt = triangles.begin(); jt != triangles.end(); jt++)
        {
            const Triangle *temp_tri = &(*temp_itor);
            if (castedRay.intersect(temp_tri)&& castedRay.validIntersectionFound())
            {
                temp_diffuse = castedRay.intersectionFound().triangle()->material()->getDiffuse();
            }
        }
    }
    if (castedRay.validIntersectionFound())
    {
        result = temp_diffuse;
    }

    return result;
}
```

And the result is shown below. This is very primitive.

![Scene_task_1_part_2_diffuse_only](https://i.imgur.com/OTtfRp0.png)

#### 3) implement diﬀuse lighting (without shadows)

After find the intersected object, next step is to calculate how every pointlight shines it. Part of the code is shown below.  

```c++
for (int i = 0; i < m_lights.size(); i++)
{
    Math::Vector3f temp_vertex= m_lights[i].position() - intersectedTriangle->center();

    Math::Vector3f dot_product = intersectedTriangle->normal().normalized()*temp_vertex.normalized().simdAbs();

    result = result+ intersectedTriangle->material()->getDiffuse() * m_lights[i].color() * dot_product.norm();

}
```

It works as expected.

![Scene_task_1_part_3_diffuse_lighting](https://i.imgur.com/tVRYyRr.png)


#### 4) integrate shadows in the computation

Shadow happens because of the blocked light. So we have to judge whether light is blocked.

```c++
bool foundObstacle(Math::Vector3f & direction, Math::Vector3f & source)
{
    CastedRay castedRay2(source, direction);

    for (auto m_geometries_itor = m_geometries.begin(); m_geometries_itor != m_geometries.end(); m_geometries_itor++)
    {
        auto tri_set = m_geometries_itor->second.getTriangles();
        for (auto tri_itor = tri_set.begin(); tri_itor != tri_set.end(); tri_itor++)
        {
            const Triangle *temp_itor_triangle = &(*tri_itor);
            if (castedRay2.intersect(temp_itor_triangle) && castedRay2.validIntersectionFound())
            {
                const RayTriangleIntersection & intersectedTriangle = castedRay2.intersectionFound();

                if (intersectedTriangle.tRayValue() < direction.norm())
                {
                    return true;
                }
            }
        }
    }
    return false;
}
```

It works as expected.

![Scene_task_1_part_4_diffuse_lighting_with_shadow](https://i.imgur.com/WBAr28P.png)



#### 5) switch to the project with CornellBox scene initDiﬀuseSpecular (some faces are now mirrors)

![Scene_task_1_part_5_diffuse_lighting_with_shadow](https://i.imgur.com/sc8ycKc.png)



#### 6) integrate specular reﬂexions

According to the equation, specular reflexion is calculated as below.

```c++
Math::Vector3f reflected_light = intersection_normal * 2.0 * dot_product_diffuse + light_vector.normalized();
double dot_product_specular = reflected_light.normalized()*ray.direction().normalized()*(-1.0);

RGBColor specular_color = tri_material->getSpecular() * m_lights[i].color() * pow(::std::max(0.0, dot_product_specular), tri_material->getShininess()) *K1 / light_vector.norm2();

result = result + specular_color;
```

![Scene_task_1_part_6_specular_lighting](https://i.imgur.com/0rGcpnc.png)



#### 7) integrate emmisse materials (none in the example)

This is easy by only adding emissive_color to the result.

```c++
RGBColor emissive_color = tri_material->getEmissive();
result = result + emissive_color;
```



#### 8) integrate ray bounces (using depth and depthmax)

```c++
//Recursively calculate rays.
Math::Vector3f direction = ray.direction().normalized() - intersection_normal * 2.0 * (ray.direction().normalized() * intersection_normal);
result = result + sendRay(Ray(intersection_point, direction), depth + 1, maxDepth, diffuseSamples, specularSamples);
```

The final result is here. It is slow. The next step is to speed up the algorithm.

![7_final_mine](https://i.imgur.com/LpokZAT.png)




## Task2 : Speed up the tracing

After task #1, we have got a nice but slow work for the ray tracing problem. And now we are asked to use KD-trees of AABB trees to avoid all triangles for intersection. KD-Tree is like a multi-dimensional binary search tree. By implementing it, the complexity of searching intersection triangle decreases from O(n) to O(logn), thus making the algorithm faster.

The code of recursively building KD-Tree ( O(nlogn) ) and using it to search intersection triangle is shown below.

```C++
class KDNode
{
    public:
    BoundingBox bbox; //BoundingBox of the included triangles
    KDNode * left; //left node
    KDNode * right;//right node
    std::deque<const Triangle * > triangles; //the pointer set of included triangles

    KDNode()
    {
        left = NULL;
        right = NULL;
    }

    void build(std::deque<const Triangle * > & in_triangles, int depth)
    {
        triangles = in_triangles;
        left = NULL;
        right = NULL;
        bbox = BoundingBox();

        if (triangles.size() == 0)
            return;

        else if (triangles.size() == 1)
        {
            bbox = BoundingBox(triangles[0]->m_bounds[0], triangles[0]->m_bounds[1]);
            left = new KDNode();
            right = new KDNode();
            left->triangles = std::deque<const Triangle * >();
            right->triangles = std::deque<const Triangle * >();
            return;
        }

        else if (triangles.size() == 2)
        {
            bbox = BoundingBox(triangles[0]->m_bounds[0], triangles[0]->m_bounds[1]);
            bbox.update(BoundingBox(triangles[1]->m_bounds[0], triangles[1]->m_bounds[1]));
            std::deque<const Triangle * > left_tris;
            std::deque<const Triangle * > right_tris;

            left_tris.push_back(triangles[0]);
            right_tris.push_back(triangles[1]);
            left = new KDNode();
            left->build(left_tris, depth + 1);
            right = new KDNode();
            right->build(right_tris, depth + 1);
            return;
        }

        else
        {

        }


        // get a bounding box surrounding all the triangles
        bbox = BoundingBox(triangles[0]->m_bounds[0], triangles[0]->m_bounds[1]);
        for (int i = 1; i < triangles.size(); i++)
        {
            bbox.update(BoundingBox(triangles[i]->m_bounds[0], triangles[i]->m_bounds[1]));
        }

        // find midpoint of all triangles
        Math::Vector3f midpt(0.0);
        for (int i = 0; i < triangles.size(); i++)
        {
            midpt = midpt + triangles[i]->getMidPoint() * (1.0 / triangles.size());
        }

        std::deque<const Triangle * > left_tris;
        std::deque<const Triangle * > right_tris;
        int axis = depth % 3;
        // split triangles
        for (int i = 0; i < triangles.size(); i++)
        {
            switch (axis)
            {
                case 0:
                    midpt[0] >= triangles[i]->getMidPoint()[0] ? right_tris.push_back(triangles[i]) : left_tris.push_back(triangles[i]);
                    break;
                case 1:
                    midpt[1] >= triangles[i]->getMidPoint()[1] ? right_tris.push_back(triangles[i]) : left_tris.push_back(triangles[i]);
                    break;
                case 2:
                    midpt[2] >= triangles[i]->getMidPoint()[2] ? right_tris.push_back(triangles[i]) : left_tris.push_back(triangles[i]);
                    break;
            }
        }
		
        //recursively build left node and right node.
        left = new KDNode();
        left->build(left_tris, depth + 1);

        right = new KDNode();
        right->build(right_tris, depth + 1);

    }

    bool hit(const Ray &ray,Triangle & hit_triangle,double & hit_distance,double & hit_u,double & hit_v) const
    {
        if (bbox.intersect(ray, -INFINITY, +INFINITY, tmin, tmax))
        {
            bool hit_tri = false;

            if (left->triangles.size() > 0 || right->triangles.size() > 0)
            {
                bool hitleft = left->hit( ray, hit_triangle, hit_distance, hit_u, hit_v);
                bool hitright = right->hit( ray, hit_triangle, hit_distance, hit_u, hit_v);
                return hitleft || hitright;
            }
            else
            {
                for (int i = 0; i < triangles.size(); i++)
                {
                    double hit_t = +INFINITY, hit_u_temp, hit_v_temp;
                    if (triangles[i]->intersection(ray, hit_t, hit_u_temp, hit_v_temp) && hit_t<hit_distance)
                    {
                        hit_tri = true;
                        hit_triangle = *triangles[i];
                        hit_distance = hit_t;
                        hit_u = hit_u_temp;
                        hit_v = hit_v_temp;
                    }
                }
                if (hit_tri)
                {
                    return true;
                }
                return false;
            }
        }
        return false;
    }
};
```

And the result is good. Scenes with nearly a million triangles is computed in less than one minute, much faster than the old O(n^2) algorithm.


## Task3 : Better and better

By adding texture, light intensity attenuation and normal interpolation, the result looks better.

```c++

RGBColor sendRay(Ray const & ray, int depth, int maxDepth, int diffuseSamples, int specularSamples, KDNode * kdtree, double distance=0.0)
{
    if (depth > maxDepth) return RGBColor(0.0, 0.0, 0.0);
    RGBColor result(0.0, 0.0, 0.0);
    CastedRay castedRay(ray);

    //Find Intersection Triangle
    Triangle hit_triangle;
    Math::Vector3f intersection_point;
    Math::Vector3f intersection_normal;

    double hit_distance=+INFINITY,hit_u,hit_v;
    if (kdtree->hit(ray, hit_triangle, hit_distance, hit_u, hit_v))
    {
        intersection_point = hit_triangle.samplePoint(hit_u, hit_v);
        intersection_normal = hit_triangle.sampleNormal(hit_u, hit_v, ray.source());//normal interpolation
    }
    else
    {
        return RGBColor(0.0, 0.0, 0.0);
    }

    //Calculate with Phong model
    Material *tri_material = hit_triangle.material();

    double K1 = 100; // diffuse_color/specular_color 10/10/10/300/3/1000/10/30/100
    double K2 = 100; // emissive_color 10/10/10/300/3/1000/10/30/100
    double K3 = 10; // Recursively 1/1/1/300/3/10/5/10/10
    for (unsigned int i = 0; i < m_lights.size(); i++)
    {
        Math::Vector3f light_vector = intersection_point - m_lights[i].position(); //light -> intersection point

        if (!foundObstacle(light_vector, m_lights[i].position(),kdtree))
        {
            //diﬀuse lighting
            double dot_product_diffuse = intersection_normal*(light_vector).normalized()*(-1.0);
            RGBColor diffuse_color = tri_material->getDiffuse() * m_lights[i].color() * ::std::max(0.0, dot_product_diffuse) 
            diffuse_color=diffuse_color * K1 / light_vector.norm2(); //light intensity attenuation

            //specular lighting
            Math::Vector3f reflected_light = intersection_normal * 2.0 * dot_product_diffuse + light_vector.normalized(); //reflected_light vector
            double dot_product_specular = reflected_light.normalized()*ray.direction().normalized()*(-1.0);
            RGBColor specular_color = tri_material->getSpecular() * m_lights[i].color() * pow(::std::max(0.0, dot_product_specular), tri_material->getShininess()) *K1 / light_vector.norm2();

            //Texture
            if (tri_material->hasTexture() && !hit_triangle.sampleTexture(hit_u, hit_v).isBlack())
            {
                diffuse_color = diffuse_color* hit_triangle.sampleTexture(hit_u, hit_v);
                specular_color = specular_color* hit_triangle.sampleTexture(hit_u, hit_v);
            }
            result = result + diffuse_color;
            result = result + specular_color;
        }

    }

    //emissive lighting
    if (!tri_material->getEmissive().isBlack())
    {
        RGBColor emissive_color = tri_material->getEmissive() * K2 / pow((distance + hit_distance), 2);

        //Texture
        if (tri_material->hasTexture() && !hit_triangle.sampleTexture(hit_u, hit_v).isBlack())
        {
            emissive_color = emissive_color*hit_triangle.sampleTexture(hit_u, hit_v);
        }
        result = result + emissive_color;
    }

    //Recursively calculate rays.
    Math::Vector3f direction = ray.direction().normalized() - intersection_normal * 2.0 * (ray.direction().normalized() * intersection_normal);
    result = result + sendRay(Ray(intersection_point, direction), depth + 1, maxDepth, diffuseSamples, specularSamples,kdtree,distance + hit_distance) *K3 / pow((distance + hit_distance),2);

    return result;
}

bool foundObstacle(Math::Vector3f & direction,const Math::Vector3f & source, KDNode * kdtree)
{
    Ray ray2(source, direction);
    Triangle hit_triangle;

    double hit_distance = +INFINITY, hit_u, hit_v;
    if (kdtree->hit(ray2, hit_triangle, hit_distance, hit_u, hit_v))
    {
        double dis = abs(hit_distance - direction.norm());
        if (dis < 1e-3)
            return false;
        else
            return true;
    }
    else
    {
        return false;
    }
}
```

some results are shown below.

![1](https://i.imgur.com/GGy3OpO.png)

![2](https://i.imgur.com/7f7irT5.png)

![3](https://i.imgur.com/vW30HDe.png)

![4](https://i.imgur.com/CPpFSjp.png)

![5](https://i.imgur.com/MtXKfGL.png)

![6](https://i.imgur.com/xuWQLLl.png)

![7](https://i.imgur.com/fgGlMDZ.png)

![8](https://i.imgur.com/KnH4ngU.png)

![9](https://i.imgur.com/vbaNn7u.png)

![11](https://i.imgur.com/yOvObjk.png)

![14](https://i.imgur.com/JuKXJZI.png)



However, when the scene only has surface lights, like `initTibetHouse` and `initTibetHouseInside`, My algorithm can't process them correctly. I tried adding the emmisse geometries into the m_light, but it didn't work. It requires future work. The result of both comes from adding point light to the scene.

![12](https://i.imgur.com/FN6YhC3.png)

![13-2](https://i.imgur.com/BmsRKqp.png)

Due to the model's unknown error, `initBoat` isn't rendered.

![10](https://i.imgur.com/TepypaS.png)


