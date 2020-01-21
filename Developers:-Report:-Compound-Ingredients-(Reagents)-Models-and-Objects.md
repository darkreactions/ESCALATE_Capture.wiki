# Summary
The latest push has been largely focused on incorporating more flexible multi-step reaction tracking for experimental pipelines.  A necessary addition was the tracking and reporting of unique reagents prepared during the course of experiments.  Reagents (aka. compound ingredients or precursors) are combinations of chemicals (or ingredients) generated through a procedure.  The concept of "models" and "objects" have been created for the purposes of clarifying models from actual performance in the lab (objects).  

![](https://previews.dropbox.com/p/thumb/AApxrckLdX613Y2z7ydYTts0cfP_ZyAsapnOFF5msghYk0IT-BK6iTVXC3Zbm1i-fL_UosdUUNGqFWEPhuLaAoQjvgTBnUgMprNxtYJ_Qd0IAnBjkRxIzVmSFEAJiZsGFDj04_yQssnI_-AtCkwYMc1bmqkrVxybqM671hd8TkcyZPfGblesnwoMMEzXZiAN4liwWll7TGpbze3h4GaRKhyU44Tg0s4GfjjXCxOQJhn_BSCLxEcYsarTkM9BN2X0QBUW6BRu9E-dGr5mB_s61zhcRcJ35p49dx6fH3tabhy7J7GDOezD3TwrduqpI06i9_kSHbKFyUOwDIKDjjs1iiAlREVEzApWYYBqC9tI_Chdal-oS9KXRcTeGwMvV8QyaHcDT0KElRtgdE_PpJ5vHMZuMA4twkE76CfGBevnpgtAHmWGQr8PmBscib1tlc3fgTCPfvt8ABu_jnYAhttXw41yMgZgpz3ljywxHtQ8iPARM0UlsPlmSfSyg1blCUCtgmhy-KbptY1qt3WC2pTLzd8-eYQGClBzhkOBVMWgqQzbkw/p.jpeg?fv_content=true&size_mode=5)

In the latest version of [Escalate_report](https://github.com/darkreactions/ESCALATE_report) (v0.8.2) we have implemented the following:
## Objects
1. Nominal Objects: Compound ingredients (reagents, precursors) which are specified at run generation.  These are the targets for creation, but not necessarily what occurred in the lab.  They are distinct from models.  See model definition below.  
2. Actual Objects: compound ingredients (reagents, precursors) which have been generated in the lab.  These objects are associated with observations such as temperature, outcome scores, etc.  They have preparation procedures which are often recorded by operators (humans or robots).  


## Models
Additional work needs to be done to define and implement satisfactory definitions...
1. Proposed definition for perovskite experiments: a model reagent or experiment is one which has the same proposed nominal concentration of chemicals as well as a similar workflow (series of actions). 
2. Alternative definitions: nominal concentration or actions are within a given threshold, only relevant variance matters (models can vary significantly if the variance is in 'irrelevant' dimensions). E.g. stir rate doesn't effect outcome, therefore variation in number of stir cycles, or duration is not a change in the model.