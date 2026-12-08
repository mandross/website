+++
title = "The mason jar test"
date = "2026-02-24"
+++

Being both a farmer and a software engineer, I occasionally find problems in farming which can be solved with a surprisingly small amount of code. One such problem is determining soil texture using the mason jar test.

## Why bother with soil texture?

The proportions of sand, silt and clay influence quite a few properties of the soil:

- Water retention and infiltration
- Nutrient retention
- Susceptibility to compaction
- Workability under different moisture conditions

Unlike nutrient content, soil texture does not change significantly from season to season. Once measured, the information remains useful for years.

## The mason jar test

There is a fairly simple way to estimate soil texture without sending samples to a laboratory. All you need is a transparent jar, water, a dispersing agent and some patience.

The procedure is as follows:

1. Collect a representative soil sample.
2. Remove stones and coarse organic material.
3. Put the soil into a jar, add water and a dispersing agent.
4. Shake vigorously.
5. Let the particles settle.
6. Measure the resulting layers.

Sand settles first, followed by silt and eventually clay. The relative thickness of each layer gives a rough estimate of the corresponding soil fraction:

```
fraction [%] = layer_height / total_height * 100
```

Simple enough.

## The problem with measurements

The layers are not always clearly distinguishable. Sand is usually easy to identify, but the boundary between silt and clay can be somewhat subjective.

There are several sources of error:

- Incomplete dispersion of soil aggregates
- Organic matter interfering with sedimentation
- Clay remaining suspended in water
- Different packing densities of the settled fractions
- Errors when measuring layer boundaries

The last two are particularly interesting. We are measuring the volume of sediment and using it to approximate proportions which are formally defined by mass.

The method is useful, but one should be aware of what is actually being measured.

## The soil texture triangle

Once we have the percentages, we need to classify the soil. The USDA soil texture triangle divides the possible combinations of sand, silt and clay into 12 classes.

For instance:

- Sand: 42%
- Silt: 38%
- Clay: 20%

According to the USDA classification, this is loam.

The triangle is a ternary diagram. Since the three fractions sum up to 100%, the problem has only two degrees of freedom and can be represented in two dimensions.

From a software engineering perspective, classification boils down to a point-in-polygon problem. From a farmer's perspective, however, it involves following diagonal lines on a rather busy diagram.

I found the latter unnecessarily cumbersome.

## A bit of software

I ended up building a small web application to automate the process.

The application takes the measured levels of the three sediment boundaries, calculates the individual layer thicknesses and their relative proportions, plots the result on the triangle and determines the soil texture class.

Interestingly, soil texture classification is not universal. The Polish classification system differs from the USDA one, both in particle size definitions and classification regions.

For that reason, the application supports two classification systems:

- USDA — English version
- Polish soil texture classification — Polish version

The calculator is available at:

https://soil.mandross.dev/

It is free and does not require an account.

## Is it good enough?

Automating the classification does not improve the quality of the measurements. It merely removes another potential source of error.

There is also a more interesting problem which the calculator does not address: spatial variability. How many samples do we actually need to characterize a field? Is one sample per 10 hectares sufficient? How much does soil texture vary within an otherwise homogeneous field?

These are probably more worthwhile questions than whether we can read the soil texture triangle with 1% accuracy.

For now, the mason jar test remains a reasonably useful, inexpensive method of getting to know one's soil. And there is no longer a need to print out the triangle.