`EVisibility` - is a **`struct`** wrapper over the inner to that `struct` bit `enum`. It determines widget's and its children's **visibility** and **hit-test-ability**.

* Visible - **Visible** and **hit-testable** (can interact with cursor). Default value.
* Collapsed - **NOT visible** and **NOT hit-testable**. Takes up NO space in the layout.
* Hidden - **NOT visible** and **NOT hit-testable**. Occupies layout space.
* HitTestInvisible - **Visible** and **NOT hit-testable**. Children in the hierarchy (if any) are also **NOT hit-testable**.
* SelfHitTestInvisible - **Visible** and **NOT hit-testable**. Hit-testing on children (if any) is **NOT affected**.
* All - the combination of all the bit enum flags meaning any visibility will do.