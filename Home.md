## Resources

* https://cran.r-project.org/web/packages/SuperLearner/vignettes/Guide-to-SuperLearner.html

## Notes

[Automated versus Do-It-Yourself Methods for Causal Inference: Lessons Learned from a Data Analysis Competition](https://projecteuclid.org/journals/statistical-science/volume-34/issue-1/Automated-versus-Do-It-Yourself-Methods-for-Causal-Inference/10.1214/18-STS667.full) by Vincent Dorie, Jennifer Hill, Uri Shalit, Marc Scott and Dan Cervone

* One way to account for difference in control and treatment group is to control for many factors
  * Requires strong parameteric assumpions
  * Or a sufficiently flexible nonparametric approach
* Want to compare a range of these approaches
* Main finding is that approaches which are flexible do better
* Shortcomings of the existing literature
  * Small selection of compared methods, unfair comparison
  * People simulate data from unrealistic scenarios, or scenarios highly tuned to their area of application. Asymptotics may be hard to apply in practise
  * File drawer effect
* How the 2016 competition addresses the shortcomings above
  * Broad call, lots of submissions. Teams submit best version of their method. Use a variety of metrics
  * ...
  * ...
  * ...