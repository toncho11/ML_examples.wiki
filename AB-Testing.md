https://towardsdatascience.com/bayesian-a-b-testing-and-its-benefits-a7bbe5cb5103
https://www.dynamicyield.com/lesson/bayesian-testing/
https://www.dynamicyield.com/lesson/bayesian-approach-to-ab-testing/

http://jakevdp.github.io/blog/2014/03/11/frequentism-and-bayesianism-a-practical-intro/

# Frequentist vs Bayesian approach to A/B Testing

In a context of very large volumes and no time constraints, the frequentist approach is easy to implement and gives satisfying results. However, the p-value concept is often misunderstood and the business may think we answer the following question while we’re not: “what is the probability that version B is better than version A?”. Whereas, Bayesian A/B testing could tackle this specific question better.

However, it implies some complex calculations and numerical integration methods. It may be a good idea to implement this method only in the context of small volumes or when we need to conclude A/B test quickly. By iterating more quickly we may also interestingly accumulate marginal gains on top of each other.