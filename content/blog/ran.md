+++
title = "RAN - The Workload That Wasn't Supposed to Be Software"
date = "2026-12-06"
+++

In 2014, Erik Meijer gave a talk titled [Software is eating the world](https://www.reaktor.com/insights-and-events/erik-meijer-software-eating-world). Twelve years later, it is interesting to look at the telecom where software took a little longer to take over.

On November 19, 2026, I had the opportunity to speak at [code::dive](https://codedive.pl/) in Wrocław about a transformation I have witnessed firsthand, from developing LTE physical-layer software to working on virtualized radio access networks and GPU acceleration. [YouTube video](https://www.youtube.com/watch?v=XfJ2rGhs-NE).

# It was not supposed to work

In 2012, Fabrice Bellard, the man behind FFmpeg and QEMU, [demonstrated an LTE base station](https://www.youtube.com/watch?v=7vnz0S52hM0) running on a conventional computer with a software-defined radio. The technology became the basis of [Amarisoft's base station software](https://www.bellard.org/lte/).

The idea was simple, at least on paper: instead of designing specialized hardware around the signal processing algorithms, implement them in software and run them on a programmable computing platform.

Those of us working in telecommunications had plenty of reasons to be skeptical. The physical layer is computationally intensive, deadlines are strict, and missing them has consequences. General-purpose computing was associated with best-effort execution, whereas telecom infrastructure was designed with five-nines availability in mind.

Over the following years, efforts such as Intel's FlexRAN and commercial vRAN implementations made the approach increasingly practical. More recently, GPUs have expanded the range of physical-layer processing that can be performed on programmable hardware.

The question is no longer simply whether it can be done. It is whether it makes economic sense.

# Designing for a workload that rarely happens

A base station needs to handle peak traffic. But how often does it actually operate at that peak?

While preparing the talk, I looked at a particularly interesting [public dataset](https://doi.org/10.5281/zenodo.17815388) published in 2026 by researchers from the Slovak University of Technology and Ericsson Slovakia, using data from CETIN Networks. It contains performance counters from a live commercial 2G, 4G and 5G network, including radio resource utilization, traffic volumes and energy consumption.

The associated [Scientific Data paper](https://doi.org/10.1038/s41597-026-07723-0) is worth reading if you are interested in how real mobile networks behave.

Network demand changes throughout the day. Even a heavily loaded site does not necessarily need its maximum processing capacity continuously. Yet hardware dedicated to a single purpose cannot easily be repurposed when the demand disappears.

An important distinction here is that radio resource utilization is not the same as processor utilization. Some physical-layer processing must happen regardless of traffic. Nevertheless, variable traffic creates an opportunity to share the capacity associated with load-dependent processing.

# The economics of software

There are good reasons to build an ASIC. For a stable, well-defined workload, specialized silicon can deliver excellent performance per watt. If the workload is sufficiently large and predictable, that advantage can justify the cost and development time.

But silicon and software have very different development cycles. A hardware design decision can take years to revisit. A software implementation can be profiled, modified and tested continuously, even if deploying it into a production telecom network takes considerably longer.

Now consider a computing platform capable of running multiple workloads. Instead of asking which processor executes a particular algorithm most efficiently, we can ask which architecture makes the best use of the infrastructure over its entire lifetime.

This is where the recent interest in AI-RAN becomes particularly interesting to me. A GPU deployed to process radio signals could also execute AI inference or other workloads when sufficient capacity is available. The challenge, of course, is to do it without compromising radio deadlines, reliability or energy efficiency.

The real competition is not necessarily between an ASIC and a GPU running the same algorithm. It is between two different ways of designing and utilizing infrastructure.

# What is next?

It took the telecommunications industry more than a decade to move from early demonstrations of software-defined base stations to serious commercial deployments of programmable RAN infrastructure. Looking back, I wonder which other domains are going through the same transition today.

Robotics, industrial automation and radars are particularly interesting candidates. AI is accelerating the development of software, and programmable computing is becoming increasingly capable. How many applications that we still think of as hardware problems will eventually become software problems?

This is a much broader topic than I could cover in twenty minutes, but I hope the talk offers a useful perspective from one industry that has been through the process.

Thanks to Ewa and the entire code::dive team for putting the conference together. It was interesting to see an event with such strong C++ roots become a meeting point for established software engineering practices and the new world of AI-assisted development.

# References

- Erik Meijer, [Software is eating the world](https://www.reaktor.com/insights-and-events/erik-meijer-software-eating-world), 2014.
- Fabrice Bellard, [LTE/NR Base Station Software](https://www.bellard.org/lte/).
- Amarisoft, [LTE eNodeB with USRP](https://www.youtube.com/watch?v=7vnz0S52hM0), 2012.
- P. Lehoczký et al., [Performance Management Counters from Live 5G, 4G and 2G Radio Access Network](https://doi.org/10.1038/s41597-026-07723-0), *Scientific Data*, 13, 1480 (2026).
- P. Lehoczký et al., [accompanying dataset on Zenodo](https://doi.org/10.5281/zenodo.17815388), 2026.
