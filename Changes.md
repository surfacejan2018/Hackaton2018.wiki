## Change Interface
**Existing**
* private final Integer value;
* private final Party lender;
* private final Party borrower;
* private UniqueIdentifier linearId;

***

**New**
* private final String ETFName;
* private final Double quantity;
* private final Double price;
* private String sponsor;
* private Actions action;
* private Double limit;