# Executive Summary
Using a dataset of 153 hybrid cars, we built and refined a series of regression models to predict MPG from MSRP, Accelrate, 
and Car Class. We first fit a baseline linear model with one-hot encoding for car class, reporting F-statistics, t-values, p-values, VIFs, and R² 
to assess fit and multicollinearity. Residual plots combined with a Park test indicated heteroscedasticity; 
to address this we applied a log transformation of the dependent variable (MPG), 
which alleviated the issue on re-testing. Scatterplots of MPG versus MSRP and Accelrate showed nonlinear relationships, 
motivating log transformations where needed. We then allowed the effect of MSRP/Accelrate to vary by car class through interaction terms, 
revealing class-specific sensitivities. Combining these steps, our final model achieved 0.663 R_sq with diagnostics and interpretable slopes.
This approach demonstrates how careful variable encoding, 
diagnostic testing with the Park test, and a log transformation of the dependent variable can yield a robust, 
actionable prediction tool for fuel efficiency across hybrid vehicle segments.
