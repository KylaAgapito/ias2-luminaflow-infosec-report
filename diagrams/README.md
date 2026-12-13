# Figure 1. LuminaFlow data-flow diagram with trust boundaries

![Figure 1](Figure1_LuminaFlow_DFD.png)

Figure 1 shows the main external entities, processes, data stores, and data flows. Dashed lines mark the trust boundaries where data crosses from a less trusted zone to a more trusted one: (TB1) the public internet to the web application; (TB2) the meter reader’s phone to Supabase; (TB3) the application server to Supabase using the privileged service-role key; and (TB4) PayMongo to the webhook endpoint. The diagram uses the four standard data-flow diagram elements described by Kendall and Kendall (2020): rectangles for external entities, ellipses for processes, open-ended boxes for data stores, and arrows for data flows. Trust boundaries are drawn following threat-modeling practice for data-flow diagrams (Microsoft, n.d.; OWASP Foundation, n.d.).

References are listed in Section 13 of the final report.
