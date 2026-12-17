# Reference
## Bill
<details><summary><code>client.Bill.AddBill(Entry, request) -> *payabli.BillResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a bill in an entrypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.AddBillRequest{
    Body: &payabli.BillOutData{
        AccountingField1: payabli.String(
            "MyInternalId",
        ),
        Attachments: &payabli.Attachments{
            &payabli.FileContent{
                Filename: payabli.String(
                    "my-doc.pdf",
                ),
                Ftype: payabli.FileContentFtypePdf.Ptr(),
                Furl: payabli.String(
                    "https://mysite.com/my-doc.pdf",
                ),
            },
        },
        BillDate: payabli.Time(
            payabli.MustParseDate(
                "2024-07-01",
            ),
        ),
        BillItems: &payabli.Billitems{
            &payabli.BillItem{
                ItemCategories: []string{
                    "deposits",
                },
                ItemCommodityCode: payabli.String(
                    "010",
                ),
                ItemCost: payabli.Float64(
                    5,
                ),
                ItemDescription: payabli.String(
                    "Deposit for materials",
                ),
                ItemMode: payabli.Int(
                    0,
                ),
                ItemProductCode: payabli.String(
                    "M-DEPOSIT",
                ),
                ItemProductName: payabli.String(
                    "Materials deposit",
                ),
                ItemQty: payabli.Int(
                    1,
                ),
                ItemTaxAmount: payabli.Float64(
                    7,
                ),
                ItemTaxRate: payabli.Float64(
                    0.075,
                ),
                ItemTotalAmount: payabli.Float64(
                    123,
                ),
                ItemUnitOfMeasure: payabli.String(
                    "SqFt",
                ),
            },
        },
        BillNumber: payabli.String(
            "ABC-123",
        ),
        Comments: payabli.String(
            "Deposit for materials",
        ),
        DueDate: payabli.Time(
            payabli.MustParseDate(
                "2024-07-01",
            ),
        ),
        EndDate: payabli.Time(
            payabli.MustParseDate(
                "2024-07-01",
            ),
        ),
        Frequency: payabli.FrequencyMonthly.Ptr(),
        Mode: payabli.Int(
            0,
        ),
        NetAmount: payabli.Float64(
            3762.87,
        ),
        Status: payabli.Int(
            1,
        ),
        Terms: payabli.TermsNet30.Ptr(),
        Vendor: &payabli.BillOutDataVendor{
            VendorNumber: payabli.String(
                "VEN-123",
            ),
        },
    },
}
client.Bill.AddBill(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.BillOutData` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Bill.GetBill(IdBill) -> *payabli.GetBillResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a bill by ID from an entrypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Bill.GetBill(
    context.TODO(),
    285,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idBill:** `int` — Payabli ID for the bill. Get this ID by querying `/api/Query/bills/` for the entrypoint or the organization.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Bill.EditBill(IdBill, request) -> *payabli.EditBillResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a bill by ID. Only unpaid bills with an Active status can be updated.

When the bill is a recurring bill (`mode` is `1`), changing its total amount (`totalAmount`), due date, frequency, or end date also updates its autopay. Changing only `netAmount` doesn't change the autopay's amount. A paused autopay stays paused. Other changes, such as comments, don't affect the autopay. A schedule change needs a due date after today and an end date after the due date, or the request returns error `3211`. An end date that isn't after today returns error `3408`.

Changing `mode` has these effects:

- Setting `mode` to `1` creates the bill's autopay and removes the bill's own vendor links. If the bill is part of a vendor link that covers other payable bills, the request returns `400`. Delete that vendor link first.
- Setting `mode` to `0` deletes the bill's autopay. Canceling the bill by setting `status` to `-99` also deletes it.

You can't change the vendor of a recurring bill. Sending a different vendor returns `400`. To pay a different vendor, delete the bill and create a new one.

If the autopay can't be updated, the request returns an error and the bill isn't saved. See [Recurring bills](/guides/pay-out-autopays-overview#recurring-bills).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.BillOutData{
    BillDate: payabli.Time(
        payabli.MustParseDate(
            "2025-07-01",
        ),
    ),
    NetAmount: payabli.Float64(
        3762.87,
    ),
}
client.Bill.EditBill(
    context.TODO(),
    285,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idBill:** `int` — Payabli ID for the bill. Get this ID by querying `/api/Query/bills/` for the entrypoint or the organization.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.BillOutData` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Bill.DeleteBill(IdBill) -> *payabli.BillResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a bill by ID.

When the bill is a recurring bill (`mode` is `1`), Payabli deletes its autopay first. If the autopay can't be deleted, the bill isn't deleted either.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Bill.DeleteBill(
    context.TODO(),
    285,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idBill:** `int` — Payabli ID for the bill. Get this ID by querying `/api/Query/bills/` for the entrypoint or the organization.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Bill.GetAttachedFromBill(IdBill, Filename) -> *payabli.FileContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a file attached to a bill, either as a binary file or as a Base64-encoded string.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.GetAttachedFromBillRequest{
    ReturnObject: payabli.Bool(
        true,
    ),
}
client.Bill.GetAttachedFromBill(
    context.TODO(),
    285,
    "0_Bill.pdf",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idBill:** `int` — Payabli ID for the bill. Get this ID by querying `/api/Query/bills/` for the entrypoint or the organization.
    
</dd>
</dl>

<dl>
<dd>

**filename:** `string` 

The filename in Payabli. Get this from the `zipName` field
in the `DocumentsRef.filelist` array returned by
`/api/Bill/{idBill}`. Example: `0_Bill.pdf`.
    
</dd>
</dl>

<dl>
<dd>

**returnObject:** `*bool` — When `true`, the request returns the file content as a Base64-encoded string.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Bill.DeleteAttachedFromBill(IdBill, Filename) -> *payabli.BillResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a file attached to a bill.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.DeleteAttachedFromBillRequest{}
client.Bill.DeleteAttachedFromBill(
    context.TODO(),
    285,
    "0_Bill.pdf",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idBill:** `int` — Payabli ID for the bill. Get this ID by querying `/api/Query/bills/` for the entrypoint or the organization.
    
</dd>
</dl>

<dl>
<dd>

**filename:** `string` 

The filename in Payabli. Get this from the `zipName` field
in the `DocumentsRef.filelist` array returned by
`/api/Bill/{idBill}`. Example: `0_Bill.pdf`.
    
</dd>
</dl>

<dl>
<dd>

**returnObject:** `*bool` — When `true`, the response includes the full bill object.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Bill.SendToApprovalBill(IdBill, request) -> *payabli.BillResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send a bill to a user or list of users to approve.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.SendToApprovalBillRequest{
    IdempotencyKey: payabli.String(
        "6B29FC40-CA47-1067-B31D-00DD010662DA",
    ),
    Body: []string{
        "approver@example.com",
    },
}
client.Bill.SendToApprovalBill(
    context.TODO(),
    285,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idBill:** `int` — Payabli ID for the bill. Get this ID by querying `/api/Query/bills/` for the entrypoint or the organization.
    
</dd>
</dl>

<dl>
<dd>

**autocreateUser:** `*bool` — Automatically create the target user for approval if they don't exist.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**request:** `[]string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Bill.ModifyApprovalBill(IdBill, request) -> *payabli.ModifyApprovalBillResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Modify the list of users the bill is sent to for approval.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := []string{
    "approver1@example.com",
    "approver2@example.com",
}
client.Bill.ModifyApprovalBill(
    context.TODO(),
    285,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idBill:** `int` — Payabli ID for the bill. Get this ID by querying `/api/Query/bills/` for the entrypoint or the organization.
    
</dd>
</dl>

<dl>
<dd>

**request:** `[]string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Bill.SetApprovedBill(IdBill, Approved) -> *payabli.SetApprovedBillResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Approve or disapprove a bill by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.SetApprovedBillRequest{}
client.Bill.SetApprovedBill(
    context.TODO(),
    285,
    "true",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idBill:** `int` — Payabli ID for the bill. Get this ID by querying `/api/Query/bills/` for the entrypoint or the organization.
    
</dd>
</dl>

<dl>
<dd>

**approved:** `string` — String representing the approved status. Accepted values: 'true' or 'false'.
    
</dd>
</dl>

<dl>
<dd>

**email:** `*string` — Email or username of user modifying approval status.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Bill.ListBills(Entry) -> *payabli.BillQueryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of bills for an entrypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListBillsRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Bill.ListBills(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response isn't filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `frequency` (`in`, `nin`, `ne`, `eq`)
- `method` (`in`, `nin`, `eq`, `ne`)
- `vendorNumber` (`eq`)
- `vendorId` (`eq`)
- `status` (`eq`, `ne`)
- `approvalUserId` (`eq`, `ne`)
- `parentOrgId` (`ne`, `eq`, `nin`, `in`)
- `approvalUserEmail` (`eq`, `ne`)
- `scheduleId` (`ne`, `eq`)

Accepted comparison operators - enclosed between parentheses:
- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array
- `nin` => not inside array

Accepted parameters:
- `limitRecord` : max number of records for query (default="20", "0" or negative value for all)
- `fromRecord` : initial record in query
Example: `totalAmount(gt)=20` returns all records with a `totalAmount` that's greater than 20.00
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Bill.ListBillsOrg(OrgId) -> *payabli.BillQueryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of bills for an organization. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListBillsOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Bill.ListBillsOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response isn't filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `frequency` (in, nin, ne, eq)
- `method` (in, nin, eq, ne)
- `vendorNumber` (eq)
- `vendorId` (eq)
- `status` (eq, ne)
- `parentOrgId` (ne, eq, nin, in)
- `approvalUserId` (eq, ne)
- `approvalUserEmail` (eq, ne)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: totalAmount(gt)=20 return all records with totalAmount greater than 20.00
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customer
<details><summary><code>client.Customer.AddCustomer(Entry, request) -> *payabli.PayabliApiResponseCustomerQuery</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a customer in an entrypoint. An identifier is required to create customer records. Change your identifier settings in Settings > Custom Fields in the Payabli Portal.
If you don't include an identifier, the record is rejected.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.AddCustomerRequest{
    Body: &payabli.CustomerData{
        CustomerNumber: payabli.String(
            "C-90010",
        ),
        Firstname: payabli.String(
            "Irene",
        ),
        Lastname: payabli.String(
            "Canizales",
        ),
        Email: payabli.String(
            "irene@canizalesconcrete.com",
        ),
        Address1: payabli.String(
            "123 Bishop's Trail",
        ),
        City: payabli.String(
            "Mountain City",
        ),
        State: payabli.String(
            "TN",
        ),
        Zip: payabli.String(
            "37612",
        ),
        Country: payabli.String(
            "US",
        ),
        TimeZone: payabli.Int(
            -5,
        ),
        IdentifierFields: &payabli.Identifierfields{
            "email",
        },
    },
}
client.Customer.AddCustomer(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entrypointfield` — The entrypoint identifier.
    
</dd>
</dl>

<dl>
<dd>

**forceCustomerCreation:** `*bool` — When `true`, the request creates a new customer record, regardless of whether customer identifiers match an existing customer.
    
</dd>
</dl>

<dl>
<dd>

**replaceExisting:** `*int` — Flag indicating to replace existing customer with a new record. Possible values: 0 (don't replace), 1 (replace). Default is `0`.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.CustomerData` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Customer.GetCustomer(CustomerId) -> *payabli.CustomerQueryRecords</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a customer's record and details. With a public API token or a temporary token, personal fields return `null`. See [API tokens](/developers/api-tokens#personal-data-and-public-or-temporary-tokens).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Customer.GetCustomer(
    context.TODO(),
    4440,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**customerId:** `int` — Payabli-generated customer ID. Maps to "Customer ID" column in the Payabli Portal.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Customer.UpdateCustomer(CustomerId, request) -> *payabli.PayabliApiResponse00Responsedatanonobject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a customer record. Include only the fields you want to change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CustomerData{
    Firstname: payabli.String(
        "Irene",
    ),
    Lastname: payabli.String(
        "Canizales",
    ),
    Address1: payabli.String(
        "145 Bishop's Trail",
    ),
    City: payabli.String(
        "Mountain City",
    ),
    State: payabli.String(
        "TN",
    ),
    Zip: payabli.String(
        "37612",
    ),
    Country: payabli.String(
        "US",
    ),
}
client.Customer.UpdateCustomer(
    context.TODO(),
    4440,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**customerId:** `int` — Payabli-generated customer ID. Maps to "Customer ID" column in the Payabli Portal.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.CustomerData` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Customer.DeleteCustomer(CustomerId) -> *payabli.PayabliApiResponse00Responsedatanonobject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a customer record.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Customer.DeleteCustomer(
    context.TODO(),
    4440,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**customerId:** `int` — Payabli-generated customer ID. Maps to "Customer ID" column in the Payabli Portal.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Customer.RequestConsent(CustomerId) -> *payabli.PayabliApiResponse00Responsedatanonobject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends the consent opt-in email to the customer email address in the customer record.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Customer.RequestConsent(
    context.TODO(),
    4440,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**customerId:** `int` — Payabli-generated customer ID. Maps to "Customer ID" column in the Payabli Portal.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Customer.LinkCustomerTransaction(CustomerId, TransId) -> *payabli.PayabliApiResponse00Responsedatanonobject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Links a customer to a transaction by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Customer.LinkCustomerTransaction(
    context.TODO(),
    4440,
    "45-as456777hhhhhhhhhh77777777-324",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**customerId:** `int` — Payabli-generated customer ID. Maps to "Customer ID" column in the Payabli Portal.
    
</dd>
</dl>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## CheckCapture
<details><summary><code>client.CheckCapture.CheckProcessing(request) -> *payabli.CheckCaptureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Captures a check for Remote Deposit Capture (RDC) using the provided check images and details. This endpoint handles the OCR extraction of check data including MICR, routing number, account number, and amount. See the [RDC guide](/developers/developer-guides/pay-in-rdc) for more details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CheckCaptureRequestBody{
    EntryPoint: "8cfec329267",
    FrontImage: "/9j/4AAQSkZJRgABAQEASABIAAD...",
    RearImage: "/9j/4AAQSkZJRgABAQEASABIAAD...",
    CheckAmount: 12550,
}
client.CheckCapture.CheckProcessing(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entryPoint:** `payabli.Entry` 
    
</dd>
</dl>

<dl>
<dd>

**frontImage:** `string` — Base64-encoded front check image. Must be JPEG or PNG format and less than 1MB. Image must show the entire check with no partial, blurry, or illegible portions.
    
</dd>
</dl>

<dl>
<dd>

**rearImage:** `string` — Base64-encoded rear check image. Must be JPEG or PNG format and less than 1MB. Image must show the entire check with no partial, blurry, or illegible portions.
    
</dd>
</dl>

<dl>
<dd>

**checkAmount:** `int` — Check amount in cents (maximum 32-bit integer value).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## MoneyIn
<details><summary><code>client.MoneyIn.Authorize(request) -> *payabli.AuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. New integrations should use the [Authorize endpoint](/developers/api-reference/moneyinV2/authorize-a-transaction), then capture, void, or refund the resulting transaction with the corresponding endpoints. Transactions created with this legacy endpoint must be managed with the legacy lifecycle endpoints — they aren't interchangeable with the current ones.
</Warning>


Authorize a card transaction. This returns an authorization code and reserves funds for the merchant. Authorized transactions aren't flagged for settlement until [captured](/developers/api-reference/moneyin/capture-an-authorized-transaction).

Only card transactions can be authorized. This endpoint can't be used for ACH transactions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RequestPaymentAuthorize{
    Body: &payabli.TransRequestBody{
        PaymentDetails: &payabli.PaymentDetail{
            TotalAmount: 1.1,
        },
        PaymentMethod: &payabli.PaymentMethod{
            PayMethodCredit: &payabli.PayMethodCredit{
                Cardexp: "cardexp",
                Cardnumber: "cardnumber",
                Method: payabli.PayMethodCreditMethodCard,
            },
        },
    },
}
client.MoneyIn.Authorize(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**forceCustomerCreation:** `*payabli.ForceCustomerCreation` — When `true`, the request creates a new customer record, regardless of whether customer identifiers match an existing customer. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.TransRequestBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Capture(TransId, Amount) -> *payabli.CaptureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. Use [POST `/capture/{transId}`](/developers/api-reference/moneyin/capture-an-authorized-transaction) instead, which supports partial captures and service fee adjustments.
</Warning>

  Capture an [authorized
transaction](/developers/api-reference/moneyin/authorize-a-transaction) to complete the transaction and move funds from the customer to merchant account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyIn.Capture(
    context.TODO(),
    "transId",
    1.1,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>

<dl>
<dd>

**amount:** `float64` — Amount to be captured. The amount can't be greater the original total amount of the transaction. `0` captures the total amount authorized in the transaction. Partial captures aren't supported.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.CaptureAuth(TransId, request) -> *payabli.CaptureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. Use it only to capture transactions originally authorized with the legacy [Authorize endpoint](/developers/api-reference/moneyin/authorize-a-transaction). New integrations should use the [Capture endpoint](/developers/api-reference/moneyinV2/capture-an-authorized-transaction), which only works on transactions authorized with the current [Authorize endpoint](/developers/api-reference/moneyinV2/authorize-a-transaction).
</Warning>

Capture an [authorized transaction](/developers/api-reference/moneyin/authorize-a-transaction) to complete the transaction and move funds from the customer to merchant account.

You can use this endpoint to capture both full and partial amounts of the original authorized transaction. See [Capture an authorized transaction](/developers/developer-guides/pay-in-auth-and-capture) for more information about this endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CaptureRequest{
    PaymentDetails: &payabli.CapturePaymentDetails{
        TotalAmount: 1.1,
    },
}
client.MoneyIn.CaptureAuth(
    context.TODO(),
    "transId",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.CaptureRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Credit(request) -> *payabli.PayabliApiResponse0</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Make a temporary microdeposit in a customer account to verify the customer's ownership and access to the target account. Reverse the microdeposit with `reverseCredit`. Payabli doesn't automatically make microdeposits when you add a bank account, so you must make the requests yourself.

This feature must be enabled by Payabli on a per-merchant basis. Contact support for help.

Each merchant has an ACH credit limit, set in its ACH configuration. The limit defaults to `0`, so Payabli rejects ACH credits until the merchant's limit is set. The amount must also be within the merchant's minimum and maximum transaction amounts. ACH credits have no count limit of their own, but the general API rate limit and the account's risk rules still apply.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RequestCredit{
    IdempotencyKey: payabli.String(
        "6B29FC40-CA47-1067-B31D-00DD010662DA",
    ),
    CustomerData: &payabli.PayorDataRequest{
        BillingAddress1: payabli.String(
            "5127 Linkwood ave",
        ),
        CustomerNumber: payabli.String(
            "C-90010",
        ),
    },
    Entrypoint: payabli.String(
        "8cfec329267",
    ),
    PaymentDetails: &payabli.PaymentDetailCredit{
        ServiceFee: payabli.Float64(
            0,
        ),
        TotalAmount: 1,
    },
    PaymentMethod: &payabli.RequestCreditPaymentMethod{
        AchAccount: payabli.String(
            "88354454",
        ),
        AchAccountType: payabli.AchaccounttypeChecking.Ptr(),
        AchHolder: payabli.String(
            "John Smith",
        ),
        AchRouting: payabli.String(
            "021000021",
        ),
        Method: payabli.RequestCreditPaymentMethodMethodAch,
    },
}
client.MoneyIn.Credit(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**forceCustomerCreation:** `*payabli.ForceCustomerCreation` — When `true`, the request creates a new customer record, regardless of whether customer identifiers match an existing customer. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**accountId:** `*payabli.AccountId` 
    
</dd>
</dl>

<dl>
<dd>

**customerData:** `*payabli.PayorDataRequest` — Object describing the customer/payor.
    
</dd>
</dl>

<dl>
<dd>

**entrypoint:** `*payabli.Entrypointfield` 
    
</dd>
</dl>

<dl>
<dd>

**orderDescription:** `*payabli.Orderdescription` 
    
</dd>
</dl>

<dl>
<dd>

**orderId:** `*payabli.OrderId` 
    
</dd>
</dl>

<dl>
<dd>

**paymentDetails:** `*payabli.PaymentDetailCredit` 
    
</dd>
</dl>

<dl>
<dd>

**paymentMethod:** `*payabli.RequestCreditPaymentMethod` — Object describing the ACH payment method to use for transaction.
    
</dd>
</dl>

<dl>
<dd>

**source:** `*payabli.Source` 
    
</dd>
</dl>

<dl>
<dd>

**subdomain:** `*payabli.Subdomain` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Details(TransId) -> *payabli.TransactionQueryRecordsCustomer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a processed transaction's details. With a public API token or a temporary token, personal fields return `null`. See [API tokens](/developers/api-tokens#personal-data-and-public-or-temporary-tokens).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyIn.Details(
    context.TODO(),
    "45-as456777hhhhhhhhhh77777777-324",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Getpaid(request) -> *payabli.PayabliApiResponseGetPaid</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. New integrations should use the [Make a transaction endpoint](/developers/api-reference/moneyinV2/make-a-transaction) and manage the resulting transaction with the corresponding void or refund endpoints. Transactions created with this legacy endpoint must be managed with the legacy lifecycle endpoints — they aren't interchangeable with the current ones.
</Warning>

Make a single transaction. This method authorizes and captures a payment in one step.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RequestPayment{
    Body: &payabli.TransRequestBody{
        PaymentDetails: &payabli.PaymentDetail{
            TotalAmount: 1.1,
        },
        PaymentMethod: &payabli.PaymentMethod{
            PayMethodCredit: &payabli.PayMethodCredit{
                Cardexp: "cardexp",
                Cardnumber: "cardnumber",
                Method: payabli.PayMethodCreditMethodCard,
            },
        },
    },
}
client.MoneyIn.Getpaid(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**achValidation:** `*payabli.AchValidation` — When `true`, enables real-time validation of ACH account and routing numbers. This is an add-on feature, contact Payabli for more information.
    
</dd>
</dl>

<dl>
<dd>

**forceCustomerCreation:** `*payabli.ForceCustomerCreation` — When `true`, the request creates a new customer record, regardless of whether customer identifiers match an existing customer. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**includeDetails:** `*bool` — When `true`, transactionDetails object is returned in the response. See a full example of the `transactionDetails` object in the [Transaction integration guide](/developers/developer-guides/money-in-transaction-add#includedetailstrue-response).
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**validationCode:** `*string` — Value obtained from user when an API generated CAPTCHA is used in payment page
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.TransRequestBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Reverse(TransId, Amount) -> *payabli.ReverseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated and only works on transactions created with the legacy endpoints. There's no equivalent in the current endpoints. For transactions created with [Make a transaction](/developers/api-reference/moneyinV2/make-a-transaction) or [Authorize](/developers/api-reference/moneyinV2/authorize-a-transaction), check the transaction's settlement status and call [Void](/developers/api-reference/moneyinV2/void-a-transaction) or [Refund](/developers/api-reference/moneyinV2/refund-a-settled-transaction) based on the result.
</Warning>

A reversal either refunds or voids a transaction independent of the transaction's settlement status. Send a reversal request for a transaction, and Payabli automatically determines whether it's a refund or void. You don't need to know whether the transaction is settled or not. This endpoint only works on transactions made with the legacy endpoints. For transactions made with the current endpoints, check the transaction's settlement status and call void or refund based on the result.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyIn.Reverse(
    context.TODO(),
    "transId",
    1.1,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>

<dl>
<dd>

**amount:** `float64` 

Amount to reverse from original transaction, minus any service fees charged on the original transaction.

The amount provided can't be greater than the original total amount of the transaction, minus service fees. For example, if a transaction was $90 plus a $10 service fee, you can reverse up to $90.

An amount equal to zero will refunds the total amount authorized minus any service fee.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Refund(TransId, Amount) -> *payabli.RefundResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. Use it only to refund transactions originally created with the legacy endpoints. New integrations should use the [Refund endpoint](/developers/api-reference/moneyinV2/refund-a-settled-transaction), which only works on transactions created with [Make a transaction](/developers/api-reference/moneyinV2/make-a-transaction) or [Authorize](/developers/api-reference/moneyinV2/authorize-a-transaction).
</Warning>

Refund a transaction that has settled and send money back to the account holder. If a transaction hasn't been settled, void it instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyIn.Refund(
    context.TODO(),
    "transId",
    1.1,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>

<dl>
<dd>

**amount:** `float64` 

Amount to refund from original transaction, minus any service fees charged on the original transaction.

The amount provided can't be greater than the original total amount of the transaction, minus service fees. For example, if a transaction was \$90 plus a \$10 service fee, you can refund up to \$90.

An amount equal to zero will refund the total amount authorized minus any service fee.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.RefundWithInstructions(TransId, request) -> *payabli.RefundWithInstructionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. Use it only to refund transactions originally created with the legacy endpoints. To refund a split-funded transaction created with [Make a transaction](/developers/api-reference/moneyinV2/make-a-transaction) or [Authorize](/developers/api-reference/moneyinV2/authorize-a-transaction), use the [Refund endpoint](/developers/api-reference/moneyinV2/refund-a-settled-transaction) with split instructions in the request body.
</Warning>

Refunds a settled transaction with split instructions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RequestRefund{}
client.MoneyIn.RefundWithInstructions(
    context.TODO(),
    "transId",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**amount:** `*float64` 

Amount to refund from original transaction, minus any service fees charged on the original transaction.

The amount provided can't be greater than the original total amount of the transaction, minus service fees. For example, if a transaction was $90 plus a $10 service fee, you can refund up to $90.

An amount equal to zero will refund the total amount authorized minus any service fee.
    
</dd>
</dl>

<dl>
<dd>

**ipaddress:** `*payabli.IpAddress` 
    
</dd>
</dl>

<dl>
<dd>

**orderDescription:** `*payabli.Orderdescription` 
    
</dd>
</dl>

<dl>
<dd>

**orderId:** `*payabli.OrderId` 
    
</dd>
</dl>

<dl>
<dd>

**refundDetails:** `*payabli.RefundDetail` 
    
</dd>
</dl>

<dl>
<dd>

**source:** `*payabli.Source` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.ReverseCredit(TransId) -> *payabli.PayabliApiResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reverse microdeposits that are used to verify customer account ownership and access. The `transId` value is returned in the success response for the original credit transaction made with `api/MoneyIn/makecredit`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyIn.ReverseCredit(
    context.TODO(),
    "45-as456777hhhhhhhhhh77777777-324",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.SendReceipt2Trans(TransId) -> *payabli.ReceiptResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send a payment receipt for a transaction.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.SendReceipt2TransRequest{
    Email: payabli.String(
        "example@email.com",
    ),
}
client.MoneyIn.SendReceipt2Trans(
    context.TODO(),
    "45-as456777hhhhhhhhhh77777777-324",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>

<dl>
<dd>

**email:** `*string` 

Email address where the payment receipt should be sent.

If not provided, the email address on file for the user owner of the transaction is used.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Validate(request) -> *payabli.ValidateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Validates a card number without running a transaction or authorizing a charge.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RequestPaymentValidate{
    IdempotencyKey: payabli.String(
        "6B29FC40-CA47-1067-B31D-00DD010662DA",
    ),
    EntryPoint: "8cfec329267",
    PaymentMethod: &payabli.RequestPaymentValidatePaymentMethod{
        Method: payabli.RequestPaymentValidatePaymentMethodMethodCard,
        Cardnumber: "4360000001000005",
        Cardexp: "12/29",
        Cardzip: "14602-8328",
        CardHolder: "Dianne Becker-Smith",
    },
}
client.MoneyIn.Validate(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**accountId:** `*payabli.AccountId` 
    
</dd>
</dl>

<dl>
<dd>

**entryPoint:** `payabli.Entrypointfield` 
    
</dd>
</dl>

<dl>
<dd>

**orderDescription:** `*payabli.Orderdescription` 
    
</dd>
</dl>

<dl>
<dd>

**orderId:** `*payabli.OrderId` 
    
</dd>
</dl>

<dl>
<dd>

**paymentMethod:** `*payabli.RequestPaymentValidatePaymentMethod` — Object describing payment method to use for transaction.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Void(TransId) -> *payabli.VoidResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. Use it only to void transactions originally created with the legacy endpoints. New integrations should use the [Void endpoint](/developers/api-reference/moneyinV2/void-a-transaction), which only works on transactions created with [Make a transaction](/developers/api-reference/moneyinV2/make-a-transaction) or [Authorize](/developers/api-reference/moneyinV2/authorize-a-transaction).
</Warning>

Cancel a transaction that hasn't been settled yet. Voiding non-captured authorizations prevents future captures. If a transaction has been settled, refund it instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyIn.Void(
    context.TODO(),
    "transId",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Getpaidv2(request) -> *payabli.V2TransactionResponseWrapper</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Make a single transaction. This method authorizes and captures a payment in one step. This is the v2 version of the `api/MoneyIn/getpaid` endpoint, and returns the unified response format. See [Pay In unified response codes reference](/guides/pay-in-unified-response-codes-reference) for more information.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RequestPaymentV2{
    Body: &payabli.TransRequestBody{
        CustomerData: &payabli.PayorDataRequest{
            CustomerId: payabli.Int64(
                int64(4440),
            ),
        },
        EntryPoint: payabli.String(
            "8cfec329267",
        ),
        Ipaddress: payabli.String(
            "255.255.255.255",
        ),
        PaymentDetails: &payabli.PaymentDetail{
            ServiceFee: payabli.Float64(
                0,
            ),
            TotalAmount: 100,
        },
        PaymentMethod: &payabli.PaymentMethod{
            PayMethodCredit: &payabli.PayMethodCredit{
                Cardcvv: payabli.String(
                    "999",
                ),
                Cardexp: "02/27",
                CardHolder: payabli.String(
                    "John Cassian",
                ),
                Cardnumber: "4111111111111111",
                Cardzip: payabli.String(
                    "12345",
                ),
                Initiator: payabli.String(
                    "payor",
                ),
                Method: payabli.PayMethodCreditMethodCard,
            },
        },
    },
}
client.MoneyIn.Getpaidv2(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**achValidation:** `*payabli.AchValidation` — When `true`, enables real-time validation of ACH account and routing numbers. This is an add-on feature, contact Payabli for more information.
    
</dd>
</dl>

<dl>
<dd>

**forceCustomerCreation:** `*payabli.ForceCustomerCreation` — When `true`, the request creates a new customer record, regardless of whether customer identifiers match an existing customer. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**validationCode:** `*string` — Value obtained from user when an API generated CAPTCHA is used in payment page
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.TransRequestBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Authorizev2(request) -> *payabli.V2TransactionResponseWrapper</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Authorize a card transaction. This returns an authorization code and reserves funds for the merchant. Authorized transactions aren't flagged for settlement until captured. This is the v2 version of the `api/MoneyIn/authorize` endpoint, and returns the unified response format. See [Pay In unified response codes reference](/guides/pay-in-unified-response-codes-reference) for more information.

**Note**: Only card transactions can be authorized. This endpoint can't be used for ACH transactions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RequestPaymentAuthorizeV2{
    Body: &payabli.TransRequestBody{
        CustomerData: &payabli.PayorDataRequest{
            CustomerId: payabli.Int64(
                int64(4440),
            ),
        },
        EntryPoint: payabli.String(
            "8cfec329267",
        ),
        Ipaddress: payabli.String(
            "255.255.255.255",
        ),
        PaymentDetails: &payabli.PaymentDetail{
            ServiceFee: payabli.Float64(
                0,
            ),
            TotalAmount: 100,
        },
        PaymentMethod: &payabli.PaymentMethod{
            PayMethodCredit: &payabli.PayMethodCredit{
                Cardcvv: payabli.String(
                    "999",
                ),
                Cardexp: "02/27",
                CardHolder: payabli.String(
                    "John Cassian",
                ),
                Cardnumber: "4111111111111111",
                Cardzip: payabli.String(
                    "12345",
                ),
                Initiator: payabli.String(
                    "payor",
                ),
                Method: payabli.PayMethodCreditMethodCard,
            },
        },
    },
}
client.MoneyIn.Authorizev2(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**forceCustomerCreation:** `*payabli.ForceCustomerCreation` — When `true`, the request creates a new customer record, regardless of whether customer identifiers match an existing customer. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.TransRequestBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Capturev2(TransId, request) -> *payabli.V2TransactionResponseWrapper</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Capture an authorized transaction to complete the transaction and move funds from the customer to merchant account. This is the v2 version of the `api/MoneyIn/capture/{transId}` endpoint, and returns the unified response format. See [Pay In unified response codes reference](/guides/pay-in-unified-response-codes-reference) for more information.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CaptureRequest{
    PaymentDetails: &payabli.CapturePaymentDetails{
        TotalAmount: 105,
        ServiceFee: payabli.Float64(
            5,
        ),
    },
}
client.MoneyIn.Capturev2(
    context.TODO(),
    "10-7d9cd67d-2d5d-4cd7-a1b7-72b8b201ec13",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.CaptureRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Refundv2(TransId, request) -> *payabli.V2TransactionResponseWrapper</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Give a full refund for a transaction that has settled and send money back to the account holder. To perform a partial refund, see [Partially refund a transaction](/developers/api-reference/moneyinV2/partial-refund-a-settled-transaction).

This is the v2 version of the refund endpoint, and returns the unified response format. See [Pay In unified response codes reference](/guides/pay-in-unified-response-codes-reference) for more information.

<Note>
  To refund a split-funded transaction, include split instructions in the request body. Omit the body for a standard refund.
</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyIn.Refundv2(
    context.TODO(),
    "10-3ffa27df-b171-44e0-b251-e95fbfc7a723",
    nil,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.RefundV2Request` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Refundv2Amount(TransId, Amount, request) -> *payabli.V2TransactionResponseWrapper</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Refund a transaction that has settled and send money back to the account holder. If `amount` is set to 0, performs a full refund. When a non-zero `amount` is provided, this endpoint performs a partial refund.

This is the v2 version of the refund endpoint, and returns the unified response format. See [Pay In unified response codes reference](/guides/pay-in-unified-response-codes-reference) for more information.

<Note>
  For a standard refund, whether full (`amount` set to 0) or partial, send no request body. Include a request body only to refund a split-funded transaction, with split instructions in `refundDetails`.
</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyIn.Refundv2Amount(
    context.TODO(),
    "10-3ffa27df-b171-44e0-b251-e95fbfc7a723",
    0,
    nil,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>

<dl>
<dd>

**amount:** `float64` — Amount to refund from original transaction, minus any service fees charged on the original transaction. If set to 0, performs a full refund.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.RefundV2Request` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyIn.Voidv2(TransId) -> *payabli.V2TransactionResponseWrapper</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel a transaction that hasn't been settled yet. Voiding non-captured authorizations prevents future captures. This is the v2 version of the `api/MoneyIn/void/{transId}` endpoint, and returns the unified response format. See [Pay In unified response codes reference](/guides/pay-in-unified-response-codes-reference) for more information.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyIn.Voidv2(
    context.TODO(),
    "10-3ffa27df-b171-44e0-b251-e95fbfc7a723",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Token
<details><summary><code>client.Token.CreateServerSideToken(request) -> *payabli.PayabliAccessTokenResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Exchanges a client ID and client secret for a short-lived Bearer access token using the OAuth2 client-credentials flow. Designed for server-to-server use: the credentials and the returned token stay on your backend. Send the returned `access_token` in the `Authorization` header as `Bearer <access_token>` on subsequent API calls. See the [OAuth authentication guide](/developers/oauth-authentication) for the full flow.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CreateServerSideTokenRequest{
    ClientId: "YOUR_CLIENT_ID",
    ClientSecret: "YOUR_CLIENT_SECRET",
}
client.Token.CreateServerSideToken(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**clientId:** `string` — The client ID issued for your integration when credentials are provisioned in the Payabli Portal.
    
</dd>
</dl>

<dl>
<dd>

**clientSecret:** `string` — The client secret issued alongside the client ID. Keep it on your backend and never expose it in client-side code.
    
</dd>
</dl>

<dl>
<dd>

**state:** `*string` — An optional opaque value echoed back in the response. Use it to correlate the request with its response.
    
</dd>
</dl>

<dl>
<dd>

**permissions:** `[]string` — An optional array of permission IDs that scopes the token to a subset of the credential's granted permissions. When omitted, the token carries all permissions granted to the credential.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Session
<details><summary><code>client.Session.InitSession(Entry, request) -> *payabli.SessionInitResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Initializes an embedded component session with the specified
configuration. Call it from your server right before you show the
component, then send the response's `data` object to your page
unchanged and pass it to the components SDK. See the
[Embedded components overview](/guides/embedded-components-overview)
for the full architecture.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.InitSessionRequest{
    Components: []*payabli.SessionComponent{
        &payabli.SessionComponent{
            Type: payabli.SessionComponentTypePayin,
            Config: &payabli.PayInSessionConfig{
                Operation: payabli.PayInSessionConfigOperationPay.Ptr(),
                Methods: []payabli.PayInSessionConfigMethodsItem{
                    payabli.PayInSessionConfigMethodsItemCard,
                    payabli.PayInSessionConfigMethodsItemAch,
                },
                PaymentDetails: &payabli.PayInSessionPaymentDetails{
                    TotalAmount: 25,
                    Currency: payabli.PayInSessionPaymentDetailsCurrencyUsd.Ptr(),
                },
                CustomerData: &payabli.PayInSessionCustomerData{
                    FirstName: payabli.String(
                        "Jane",
                    ),
                    LastName: payabli.String(
                        "Doe",
                    ),
                    CustomerNumber: payabli.String(
                        "C-90010",
                    ),
                },
            },
        },
    },
    EntryPoint: "8cfec329267",
    AllowedParentOrigins: []string{
        "https://checkout.example.com",
    },
}
client.Session.InitSession(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` 

The entry name of the organization or paypoint that your API
credentials belong to. This can differ from `entryPoint` in the
request body, which identifies the paypoint that processes the
payment.
    
</dd>
</dl>

<dl>
<dd>

**components:** `[]*payabli.SessionComponent` 

The embedded components to initialize in this session. A session
can hold up to 20 components.
    
</dd>
</dl>

<dl>
<dd>

**entryPoint:** `payabli.Entrypointfield` 
    
</dd>
</dl>

<dl>
<dd>

**allowedParentOrigins:** `[]string` 

The origins of the pages that can embed this session's components,
such as `https://checkout.example.com`. The components don't render
on any other origin.

Each origin is a scheme and host, with an optional port and no path,
query, or wildcard. Use `https`. For local development, plain `http`
works only with a host on your own machine, such as
`http://localhost:5173`. List up to 10 origins.
    
</dd>
</dl>

<dl>
<dd>

**theme:** `*payabli.SessionTheme` 
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `map[string]string` — Arbitrary key-value data to associate with the session.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Subscription
<details><summary><code>client.Subscription.GetSubscription(SubId) -> *payabli.SubscriptionQueryRecords</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single subscription's details. With a public API token or a temporary token, personal fields return `null`. See [API tokens](/developers/api-tokens#personal-data-and-public-or-temporary-tokens).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Subscription.GetSubscription(
    context.TODO(),
    231,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subId:** `int` — The subscription ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Subscription.UpdateSubscription(SubId, request) -> *payabli.UpdateSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a subscription's details.

Any update that doesn't send `setPause: true` resumes a paused subscription. When you resume a subscription without `scheduleDetails` and its `NextDate` is today or earlier, Payabli moves `NextDate` forward by whole cycles until it's after today (UTC), and doesn't charge the skipped cycles. See [Resume a subscription](/guides/pay-in-developer-subscriptions-manage#resume-a-subscription) for details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RequestUpdateSchedule{
    SetPause: payabli.Bool(
        true,
    ),
}
client.Subscription.UpdateSubscription(
    context.TODO(),
    231,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subId:** `int` — The subscription ID.
    
</dd>
</dl>

<dl>
<dd>

**invoiceData:** `*payabli.BillData` — Object describing an invoice linked to the subscription. Replaces the subscription's existing invoice data entirely. Send `null` to remove it, or leave it out to keep the current invoice data. See [Update a subscription](/guides/pay-in-developer-subscriptions-manage#update-a-subscription) for details.
    
</dd>
</dl>

<dl>
<dd>

**paymentDetails:** `*payabli.PaymentDetail` — Object describing details of the payment. For Regular subscriptions, skip a payment by setting `totalAmount` to 0; payments pause until you update it to a non-zero value, and `serviceFee` must also be 0 when `totalAmount` is 0. For BalanceDriven subscriptions, any `totalAmount` you send is accepted but ignored at run time. Each run charges the payor's live balance, and a zero balance is skipped.
    
</dd>
</dl>

<dl>
<dd>

**scheduleDetails:** `*payabli.ScheduleDetail` — Object describing the schedule for subscription
    
</dd>
</dl>

<dl>
<dd>

**setPause:** `*payabli.SetPause` 

Send `true` to pause the subscription. No payments are processed while it's paused.

Any update that doesn't send `setPause: true` resumes a paused subscription, including an update that only changes the payment method. When you resume a subscription without `scheduleDetails` and its `NextDate` is today or earlier, Payabli moves `NextDate` forward by whole cycles until it's after today (UTC). The skipped cycles aren't charged. Each one reduces `LeftCycles`, and `EndDate` doesn't change. If no cycle is left before `EndDate`, the request fails with `400 Bad Request` and the subscription stays paused. The `responseData.explanation` is `Subscription has no remaining cycles. Send scheduleDetails with a new schedule to resume it.`
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Subscription.RemoveSubscription(SubId) -> *payabli.RemoveSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a subscription, autopay, or recurring payment and prevents future charges.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Subscription.RemoveSubscription(
    context.TODO(),
    231,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subId:** `int` — The subscription ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Subscription.NewSubscription(request) -> *payabli.AddSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a subscription or scheduled payment to run at a specified time and frequency. You can use stored payment method tokens for card, ACH, and digital wallets by passing them into the `paymentMethod.storedMethodId` field.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RequestSchedule{
    CustomerData: &payabli.PayorDataRequest{
        CustomerId: payabli.Int64(
            int64(4440),
        ),
    },
    EntryPoint: payabli.String(
        "8cfec329267",
    ),
    PaymentDetails: &payabli.PaymentDetail{
        ServiceFee: payabli.Float64(
            0,
        ),
        TotalAmount: 100,
    },
    PaymentMethod: &payabli.RequestSchedulePaymentMethod{
        PayMethodCredit: &payabli.PayMethodCredit{
            Cardcvv: payabli.String(
                "123",
            ),
            Cardexp: "12/29",
            CardHolder: payabli.String(
                "John Cassian",
            ),
            Cardnumber: "4111111111111111",
            Cardzip: payabli.String(
                "37615",
            ),
            Initiator: payabli.String(
                "payor",
            ),
            Method: payabli.PayMethodCreditMethodCard,
        },
    },
    ScheduleDetails: &payabli.ScheduleDetail{
        EndDate: payabli.String(
            "2027-12-31",
        ),
        Frequency: payabli.FrequencyWeekly.Ptr(),
        PlanId: payabli.Int(
            1,
        ),
        StartDate: payabli.String(
            "2027-01-01",
        ),
    },
}
client.Subscription.NewSubscription(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**forceCustomerCreation:** `*payabli.ForceCustomerCreation` — When `true`, the request creates a new customer record, regardless of whether customer identifiers match an existing customer. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**customerData:** `*payabli.PayorDataRequest` — Object describing the customer/payor.
    
</dd>
</dl>

<dl>
<dd>

**entryPoint:** `*payabli.Entrypointfield` 
    
</dd>
</dl>

<dl>
<dd>

**invoiceData:** `*payabli.BillData` — Object describing an Invoice linked to the subscription.
    
</dd>
</dl>

<dl>
<dd>

**paymentDetails:** `*payabli.PaymentDetail` — Object describing details of the payment. For Regular subscriptions, skip a payment by setting `totalAmount` to 0; payments pause until you update it to a non-zero value, and `serviceFee` must also be 0 when `totalAmount` is 0. For BalanceDriven subscriptions, any `totalAmount` you send is accepted but ignored at run time. Each run charges the payor's live balance, and a zero balance is skipped.
    
</dd>
</dl>

<dl>
<dd>

**paymentMethod:** `*payabli.RequestSchedulePaymentMethod` — Information about the payment method for the transaction. Required and recommended fields for each payment method type are described in each schema below.
    
</dd>
</dl>

<dl>
<dd>

**scheduleDetails:** `*payabli.ScheduleDetail` — Object describing the schedule for subscription.
    
</dd>
</dl>

<dl>
<dd>

**setPause:** `*payabli.SetPause` 
    
</dd>
</dl>

<dl>
<dd>

**source:** `*payabli.Source` 
    
</dd>
</dl>

<dl>
<dd>

**subdomain:** `*payabli.Subdomain` 
    
</dd>
</dl>

<dl>
<dd>

**subscriptionType:** `*payabli.SubscriptionType` — Subscription type. Defaults to `Regular` when omitted. Can't be changed after the subscription is created. If you send it to the update endpoint, it's ignored.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Invoice
<details><summary><code>client.Invoice.AddInvoice(Entry, request) -> *payabli.InvoiceResponseWithoutData</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an invoice in an entrypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.AddInvoiceRequest{
    Body: &payabli.InvoiceDataRequest{
        CustomerData: &payabli.PayorDataRequest{
            CustomerNumber: payabli.String(
                "C-90010",
            ),
            FirstName: payabli.String(
                "Tamara",
            ),
            LastName: payabli.String(
                "Bagratoni",
            ),
        },
        InvoiceData: &payabli.BillData{
            Discount: payabli.Float64(
                10,
            ),
            Frequency: payabli.FrequencyOneTime.Ptr(),
            InvoiceAmount: payabli.Float64(
                1082.37,
            ),
            InvoiceDate: payabli.Time(
                payabli.MustParseDate(
                    "2025-10-19",
                ),
            ),
            InvoiceNumber: payabli.String(
                "INV-2345",
            ),
            InvoiceStatus: payabli.Int(
                1,
            ),
            InvoiceType: payabli.Int(
                0,
            ),
            Items: []*payabli.BillItem{
                &payabli.BillItem{
                    ItemCost: payabli.Float64(
                        100,
                    ),
                    ItemDescription: payabli.String(
                        "Consultation for Georgian tours",
                    ),
                    ItemMode: payabli.Int(
                        2,
                    ),
                    ItemProductName: payabli.String(
                        "Adventure Consult",
                    ),
                    ItemQty: payabli.Int(
                        2,
                    ),
                    ItemTotalAmount: payabli.Float64(
                        200,
                    ),
                },
                &payabli.BillItem{
                    ItemCost: payabli.Float64(
                        882.37,
                    ),
                    ItemDescription: payabli.String(
                        "Deposit for trip planning",
                    ),
                    ItemMode: payabli.Int(
                        2,
                    ),
                    ItemProductName: payabli.String(
                        "Deposit ",
                    ),
                    ItemQty: payabli.Int(
                        1,
                    ),
                    ItemTotalAmount: payabli.Float64(
                        882.37,
                    ),
                },
            },
        },
    },
}
client.Invoice.AddInvoice(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**forceCustomerCreation:** `*payabli.ForceCustomerCreation` — When `true`, the request creates a new customer record, regardless of whether customer identifiers match an existing customer. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.InvoiceDataRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Invoice.GetAttachedFileFromInvoice(IdInvoice, Filename) -> *payabli.FileContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a file attached to an invoice. A public API token or a temporary token gets HTTP `403 Forbidden` with no file. See [API tokens](/developers/api-tokens#personal-data-and-public-or-temporary-tokens).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.GetAttachedFileFromInvoiceRequest{}
client.Invoice.GetAttachedFileFromInvoice(
    context.TODO(),
    1,
    "filename",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idInvoice:** `int` — Invoice ID
    
</dd>
</dl>

<dl>
<dd>

**filename:** `string` 

The filename in Payabli. Get this from the `zipName` field
in the `DocumentsRef.filelist` array returned by
`/api/Invoice/{idInvoice}`. Example: `0_Bill.pdf`.
    
</dd>
</dl>

<dl>
<dd>

**returnObject:** `*bool` — When `true`, the request returns the file content as a Base64-encoded string.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Invoice.DeleteAttachedFromInvoice(IdInvoice, Filename) -> *payabli.InvoiceResponseWithoutData</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a file attached to an invoice.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Invoice.DeleteAttachedFromInvoice(
    context.TODO(),
    23548884,
    "0_Bill.pdf",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idInvoice:** `int` — Invoice ID
    
</dd>
</dl>

<dl>
<dd>

**filename:** `string` 

The filename in Payabli. Get this from the `zipName` field
in the `DocumentsRef.filelist` array returned by
`/api/Invoice/{idInvoice}`. Example: `0_Bill.pdf`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Invoice.GetInvoice(IdInvoice) -> *payabli.GetInvoiceRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single invoice by ID. With a public API token or a temporary token, personal fields return `null`. See [API tokens](/developers/api-tokens#personal-data-and-public-or-temporary-tokens).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Invoice.GetInvoice(
    context.TODO(),
    23548884,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idInvoice:** `int` — Invoice ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Invoice.EditInvoice(IdInvoice, request) -> *payabli.InvoiceResponseWithoutData</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates details for a single invoice in an entrypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.EditInvoiceRequest{
    Body: &payabli.InvoiceDataRequest{
        InvoiceData: &payabli.BillData{
            InvoiceAmount: payabli.Float64(
                982.37,
            ),
            InvoiceDate: payabli.Time(
                payabli.MustParseDate(
                    "2025-10-19",
                ),
            ),
            InvoiceNumber: payabli.String(
                "INV-2345",
            ),
            Items: []*payabli.BillItem{
                &payabli.BillItem{
                    ItemCost: payabli.Float64(
                        882.37,
                    ),
                    ItemDescription: payabli.String(
                        "Deposit for trip planning",
                    ),
                    ItemProductName: payabli.String(
                        "Deposit",
                    ),
                    ItemQty: payabli.Int(
                        1,
                    ),
                },
            },
        },
    },
}
client.Invoice.EditInvoice(
    context.TODO(),
    23548884,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idInvoice:** `int` — Invoice ID
    
</dd>
</dl>

<dl>
<dd>

**forceCustomerCreation:** `*bool` — When `true`, the request creates a new customer record, regardless of whether customer identifiers match an existing customer.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.InvoiceDataRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Invoice.DeleteInvoice(IdInvoice) -> *payabli.InvoiceResponseWithoutData</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a single invoice from an entrypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Invoice.DeleteInvoice(
    context.TODO(),
    23548884,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idInvoice:** `int` — Invoice ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Invoice.GetInvoiceNumber(Entry) -> *payabli.InvoiceNumberResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the next available invoice number for a paypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Invoice.GetInvoiceNumber(
    context.TODO(),
    "8cfec329267",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Invoice.ListInvoices(Entry) -> *payabli.QueryInvoiceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of invoices for an entrypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListInvoicesRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Invoice.ListInvoices(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

Accepted field names:

- `invoiceDate` (gt, ge, lt, le, eq, ne)
- `dueDate` (gt, ge, lt, le, eq, ne)
- `sentDate` (gt, ge, lt, le, eq, ne)
- `frequency` (in, nin,ne, eq)
- `invoiceType` (eq, ne)
- `payTerms` (in, nin, eq, ne)
- `paypointId` (ne, eq)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `paidAmount` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `invoiceNumber` (ct, nct, eq, ne)
- `purchaseOrder` (ct, nct, eq, ne)
- `itemProductCode` (ct, nct)
- `itemDescription` (ct, nct)
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId` (eq)
- `paylinkId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name

Accepted comparison operators - enclosed between parentheses:

- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: totalAmount(gt)=20 return all records with totalAmount greater than 20.00
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Invoice.ListInvoicesOrg(OrgId) -> *payabli.QueryInvoiceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of invoices for an org. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListInvoicesOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Invoice.ListInvoicesOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

Accepted field names:

- `invoiceDate` (gt, ge, lt, le, eq, ne)
- `dueDate` (gt, ge, lt, le, eq, ne)
- `sentDate` (gt, ge, lt, le, eq, ne)
- `frequency` (in, nin,ne, eq)
- `invoiceType` (eq, ne)
- `payTerms` (in, nin, eq, ne)
- `paypointId` (ne, eq)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `paidAmount` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `invoiceNumber` (ct, nct, eq, ne)
- `purchaseOrder` (ct, nct, eq, ne)
- `itemProductCode` (ct, nct)
- `itemDescription` (ct, nct)
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId` (eq)
- `paylinkId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name

Accepted comparison operators - enclosed between parentheses:

- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: totalAmount(gt)=20 return all records with totalAmount greater than 20.00
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Invoice.SendInvoice(IdInvoice) -> *payabli.SendInvoiceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends an invoice from an entrypoint via email.

Requires a token with the `invoices_update` permission. A token
without it gets `403 Forbidden` with an empty response body.

An invoice can be sent up to 5 times in 24 hours, counted from the
first send. Only sends that go out count toward the limit. Further
sends return `429 Too Many Requests` until the 24-hour window ends.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.SendInvoiceRequest{
    Attachfile: payabli.Bool(
        true,
    ),
    Mail2: payabli.String(
        "tamara@example.com",
    ),
}
client.Invoice.SendInvoice(
    context.TODO(),
    23548884,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idInvoice:** `int` — Invoice ID
    
</dd>
</dl>

<dl>
<dd>

**attachfile:** `*bool` — When `true`, attaches a PDF version of invoice to the email.
    
</dd>
</dl>

<dl>
<dd>

**mail2:** `*string` — Email address where the invoice will be sent to. If this parameter isn't included, Payabli uses the email address on file for the customer owner of the invoice.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Invoice.GetInvoicePdf(IdInvoice) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Export a single invoice in PDF format.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Invoice.GetInvoicePdf(
    context.TODO(),
    23548884,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idInvoice:** `int` — Invoice ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## PaymentLink
<details><summary><code>client.PaymentLink.AddPayLinkFromInvoice(IdInvoice, request) -> *payabli.PayabliApiResponsePaymentLinks</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates a payment link for an invoice from the invoice ID.

The payment page configuration blocks (`logo`, `page`, `paymentMethods`, `review`, `messageBeforePaying`, `paymentButton`, `notes`, `contactUs`, and `settings`) are optional. When you omit a block, Payabli applies a default rather than hiding it. The block is enabled at a fixed display order, so the generated page stays complete and branded. To hide a section, send the block explicitly with `enabled` set to `false`. An explicit value is always honored and is never replaced by a default. For each block's default, see its description in the request body.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.PayLinkDataInvoice{
    Mail2: payabli.String(
        "jo@example.com; ceo@example.com",
    ),
    ContactUs: &payabli.ContactElement{
        EmailLabel: payabli.String(
            "Email",
        ),
        Enabled: payabli.Bool(
            true,
        ),
        Header: payabli.String(
            "Contact Us",
        ),
        Order: payabli.Int(
            0,
        ),
        PaymentIcons: payabli.Bool(
            true,
        ),
        PhoneLabel: payabli.String(
            "Phone",
        ),
    },
    Invoices: &payabli.InvoiceElement{
        Enabled: payabli.Bool(
            true,
        ),
        InvoiceLink: &payabli.LabelElement{
            Enabled: payabli.Bool(
                true,
            ),
            Label: payabli.String(
                "View Invoice",
            ),
            Order: payabli.Int(
                0,
            ),
        },
        Order: payabli.Int(
            0,
        ),
        ViewInvoiceDetails: &payabli.LabelElement{
            Enabled: payabli.Bool(
                true,
            ),
            Label: payabli.String(
                "Invoice Details",
            ),
            Order: payabli.Int(
                0,
            ),
        },
    },
    Logo: &payabli.Element{
        Enabled: payabli.Bool(
            true,
        ),
        Order: payabli.Int(
            0,
        ),
    },
    MessageBeforePaying: &payabli.LabelElement{
        Enabled: payabli.Bool(
            true,
        ),
        Label: payabli.String(
            "Please review your payment details",
        ),
        Order: payabli.Int(
            0,
        ),
    },
    Notes: &payabli.NoteElement{
        Enabled: payabli.Bool(
            true,
        ),
        Header: payabli.String(
            "Additional Notes",
        ),
        Order: payabli.Int(
            0,
        ),
        Placeholder: payabli.String(
            "Enter any additional notes here",
        ),
        Value: payabli.String(
            "",
        ),
    },
    Page: &payabli.PageElement{
        Description: payabli.String(
            "Complete your payment securely",
        ),
        Enabled: payabli.Bool(
            true,
        ),
        Header: payabli.String(
            "Payment Page",
        ),
        Order: payabli.Int(
            0,
        ),
    },
    PaymentButton: &payabli.LabelElement{
        Enabled: payabli.Bool(
            true,
        ),
        Label: payabli.String(
            "Pay Now",
        ),
        Order: payabli.Int(
            0,
        ),
    },
    PaymentMethods: &payabli.MethodElement{
        AllMethodsChecked: payabli.Bool(
            true,
        ),
        Enabled: payabli.Bool(
            true,
        ),
        Header: payabli.String(
            "Payment Methods",
        ),
        Methods: &payabli.MethodsList{
            Amex: payabli.Bool(
                true,
            ),
            ApplePay: payabli.Bool(
                true,
            ),
            Discover: payabli.Bool(
                true,
            ),
            ECheck: payabli.Bool(
                true,
            ),
            Mastercard: payabli.Bool(
                true,
            ),
            Visa: payabli.Bool(
                true,
            ),
        },
        Order: payabli.Int(
            0,
        ),
        Settings: &payabli.MethodElementSettings{
            ApplePay: &payabli.MethodElementSettingsApplePay{
                ButtonStyle: payabli.MethodElementSettingsApplePayButtonStyleBlack.Ptr(),
                ButtonType: payabli.MethodElementSettingsApplePayButtonTypePay.Ptr(),
                Language: payabli.MethodElementSettingsApplePayLanguageEnUs.Ptr(),
            },
        },
    },
    Payor: &payabli.PayorElement{
        Enabled: payabli.Bool(
            true,
        ),
        Fields: []*payabli.PayorFields{
            &payabli.PayorFields{
                Display: payabli.Bool(
                    true,
                ),
                Fixed: payabli.Bool(
                    true,
                ),
                Identifier: payabli.Bool(
                    true,
                ),
                Label: payabli.String(
                    "Full Name",
                ),
                Name: payabli.String(
                    "fullName",
                ),
                Order: payabli.Int(
                    0,
                ),
                Required: payabli.Bool(
                    true,
                ),
                Validation: payabli.String(
                    "alpha",
                ),
                Value: payabli.String(
                    "",
                ),
                Width: payabli.Int(
                    0,
                ),
            },
        },
        Header: payabli.String(
            "Payor Information",
        ),
        Order: payabli.Int(
            0,
        ),
    },
    Review: &payabli.HeaderElement{
        Enabled: payabli.Bool(
            true,
        ),
        Header: payabli.String(
            "Review Payment",
        ),
        Order: payabli.Int(
            0,
        ),
    },
    Settings: &payabli.PagelinkSetting{
        Color: payabli.String(
            "#000000",
        ),
        CustomCssUrl: payabli.String(
            "https://example.com/custom.css",
        ),
        Language: payabli.String(
            "en",
        ),
        PageLogo: &payabli.FileContent{
            FContent: payabli.String(
                "PHN2ZyB2aWV3Qm94PSIwIDAgODAwIDEwMDAiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CiAgPCEtLSBCYWNrZ3JvdW5kIC0tPgogIDxyZWN0IHdpZHRoPSI4MDAiIGhlaWdodD0iMTAwMCIgZmlsbD0id2hpdGUiLz4KICAKICA8IS0tIENvbXBhbnkgSGVhZGVyIC0tPgogIDx0ZXh0IHg9IjQwIiB5PSI2MCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjI0IiBmb250LXdlaWdodD0iYm9sZCIgZmlsbD0iIzJjM2U1MCI+R3J1enlhIEFkdmVudHVyZSBPdXRmaXR0ZXJzPC90ZXh0PgogIDxsaW5lIHgxPSI0MCIgeTE9IjgwIiB4Mj0iNzYwIiB5Mj0iODAiIHN0cm9rZT0iIzJjM2U1MCIgc3Ryb2tlLXdpZHRoPSIyIi8+CiAgCiAgPCEtLSBDb21wYW55IERldGFpbHMgLS0+CiAgPHRleHQgeD0iNDAiIHk9IjExMCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjE0IiBmaWxsPSIjMzQ0OTVlIj4xMjMgTW91bnRhaW4gVmlldyBSb2FkPC90ZXh0PgogIDx0ZXh0IHg9IjQwIiB5PSIxMzAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZmlsbD0iIzM0NDk1ZSI+VGJpbGlzaSwgR2VvcmdpYSAwMTA1PC90ZXh0PgogIDx0ZXh0IHg9IjQwIiB5PSIxNTAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZmlsbD0iIzM0NDk1ZSI+VGVsOiArOTk1IDMyIDEyMyA0NTY3PC90ZXh0PgogIDx0ZXh0IHg9IjQwIiB5PSIxNzAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZmlsbD0iIzM0NDk1ZSI+RW1haWw6IGluZm9AZ3J1enlhYWR2ZW50dXJlcy5jb208L3RleHQ+CgogIDwhLS0gSW52b2ljZSBUaXRsZSAtLT4KICA8dGV4dCB4PSI2MDAiIHk9IjExMCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjI0IiBmb250LXdlaWdodD0iYm9sZCIgZmlsbD0iIzJjM2U1MCI+SU5WT0lDRTwvdGV4dD4KICA8dGV4dCB4PSI2MDAiIHk9IjE0MCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjE0IiBmaWxsPSIjMzQ0OTVlIj5EYXRlOiAxMi8xMS8yMDI0PC90ZXh0PgogIDx0ZXh0IHg9IjYwMCIgeT0iMTYwIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMTQiIGZpbGw9IiMzNDQ5NWUiPkludm9pY2UgIzogR1JaLTIwMjQtMTEyMzwvdGV4dD4KCiAgPCEtLSBCaWxsIFRvIFNlY3Rpb24gLS0+CiAgPHRleHQgeD0iNDAiIHk9IjIyMCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjE2IiBmb250LXdlaWdodD0iYm9sZCIgZmlsbD0iIzJjM2U1MCI+QklMTCBUTzo8L3RleHQ+CiAgPHJlY3QgeD0iNDAiIHk9IjIzNSIgd2lkdGg9IjMwMCIgaGVpZ2h0PSI4MCIgZmlsbD0iI2Y3ZjlmYSIvPgogIDx0ZXh0IHg9IjUwIiB5PSIyNjAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZmlsbD0iIzM0NDk1ZSI+W0N1c3RvbWVyIE5hbWVdPC90ZXh0PgogIDx0ZXh0IHg9IjUwIiB5PSIyODAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZmlsbD0iIzM0NDk1ZSI+W0FkZHJlc3MgTGluZSAxXTwvdGV4dD4KICA8dGV4dCB4PSI1MCIgeT0iMzAwIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMTQiIGZpbGw9IiMzNDQ5NWUiPltDaXR5LCBDb3VudHJ5XTwvdGV4dD4KCiAgPCEtLSBUYWJsZSBIZWFkZXJzIC0tPgogIDxyZWN0IHg9IjQwIiB5PSIzNDAiIHdpZHRoPSI3MjAiIGhlaWdodD0iMzAiIGZpbGw9IiMyYzNlNTAiLz4KICA8dGV4dCB4PSI1MCIgeT0iMzYwIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMTQiIGZvbnQtd2VpZ2h0PSJib2xkIiBmaWxsPSJ3aGl0ZSI+RGVzY3JpcHRpb248L3RleHQ+CiAgPHRleHQgeD0iNDUwIiB5PSIzNjAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZm9udC13ZWlnaHQ9ImJvbGQiIGZpbGw9IndoaXRlIj5RdWFudGl0eTwvdGV4dD4KICA8dGV4dCB4PSI1NTAiIHk9IjM2MCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjE0IiBmb250LXdlaWdodD0iYm9sZCIgZmlsbD0id2hpdGUiPlJhdGU8L3RleHQ+CiAgPHRleHQgeD0iNjgwIiB5PSIzNjAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZm9udC13ZWlnaHQ9ImJvbGQiIGZpbGw9IndoaXRlIj5BbW91bnQ8L3RleHQ+CgogIDwhLS0gVGFibGUgUm93cyAtLT4KICA8cmVjdCB4PSI0MCIgeT0iMzcwIiB3aWR0aD0iNzIwIiBoZWlnaHQ9IjMwIiBmaWxsPSIjZjdmOWZhIi8+CiAgPHRleHQgeD0iNTAiIHk9IjM5MCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjE0IiBmaWxsPSIjMzQ0OTVlIj5Nb3VudGFpbiBDbGltYmluZyBFcXVpcG1lbnQgUmVudGFsPC90ZXh0PgogIDx0ZXh0IHg9IjQ1MCIgeT0iMzkwIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMTQiIGZpbGw9IiMzNDQ5NWUiPjE8L3RleHQ+CiAgPHRleHQgeD0iNTUwIiB5PSIzOTAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZmlsbD0iIzM0NDk1ZSI+JDI1MC4wMDwvdGV4dD4KICA8dGV4dCB4PSI2ODAiIHk9IjM5MCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjE0IiBmaWxsPSIjMzQ0OTVlIj4kMjUwLjAwPC90ZXh0PgoKICA8cmVjdCB4PSI0MCIgeT0iNDAwIiB3aWR0aD0iNzIwIiBoZWlnaHQ9IjMwIiBmaWxsPSJ3aGl0ZSIvPgogIDx0ZXh0IHg9IjUwIiB5PSI0MjAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZmlsbD0iIzM0NDk1ZSI+R3VpZGVkIFRyZWsgUGFja2FnZSAtIDIgRGF5czwvdGV4dD4KICA8dGV4dCB4PSI0NTAiIHk9IjQyMCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjE0IiBmaWxsPSIjMzQ0OTVlIj4xPC90ZXh0PgogIDx0ZXh0IHg9IjU1MCIgeT0iNDIwIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMTQiIGZpbGw9IiMzNDQ5NWUiPiQ0MDAuMDA8L3RleHQ+CiAgPHRleHQgeD0iNjgwIiB5PSI0MjAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZmlsbD0iIzM0NDk1ZSI+JDQwMC4wMDwvdGV4dD4KCiAgPHJlY3QgeD0iNDAiIHk9IjQzMCIgd2lkdGg9IjcyMCIgaGVpZ2h0PSIzMCIgZmlsbD0iI2Y3ZjlmYSIvPgogIDx0ZXh0IHg9IjUwIiB5PSI0NTAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZmlsbD0iIzM0NDk1ZSI+U2FmZXR5IEVxdWlwbWVudCBQYWNrYWdlPC90ZXh0PgogIDx0ZXh0IHg9IjQ1MCIgeT0iNDUwIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMTQiIGZpbGw9IiMzNDQ5NWUiPjE8L3RleHQ+CiAgPHRleHQgeD0iNTUwIiB5PSI0NTAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZmlsbD0iIzM0NDk1ZSI+JDE1MC4wMDwvdGV4dD4KICA8dGV4dCB4PSI2ODAiIHk9IjQ1MCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjE0IiBmaWxsPSIjMzQ0OTVlIj4kMTUwLjAwPC90ZXh0PgoKICA8IS0tIFRvdGFscyAtLT4KICA8bGluZSB4MT0iNDAiIHkxPSI0ODAiIHgyPSI3NjAiIHkyPSI0ODAiIHN0cm9rZT0iIzJjM2U1MCIgc3Ryb2tlLXdpZHRoPSIxIi8+CiAgPHRleHQgeD0iNTUwIiB5PSI1MTAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZm9udC13ZWlnaHQ9ImJvbGQiIGZpbGw9IiMzNDQ5NWUiPlN1YnRvdGFsOjwvdGV4dD4KICA8dGV4dCB4PSI2ODAiIHk9IjUxMCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjE0IiBmaWxsPSIjMzQ0OTVlIj4kODAwLjAwPC90ZXh0PgogIDx0ZXh0IHg9IjU1MCIgeT0iNTM1IiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMTQiIGZvbnQtd2VpZ2h0PSJib2xkIiBmaWxsPSIjMzQ0OTVlIj5UYXggKDE4JSk6PC90ZXh0PgogIDx0ZXh0IHg9IjY4MCIgeT0iNTM1IiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMTQiIGZpbGw9IiMzNDQ5NWUiPiQxNDQuMDA8L3RleHQ+CiAgPHRleHQgeD0iNTUwIiB5PSI1NzAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNiIgZm9udC13ZWlnaHQ9ImJvbGQiIGZpbGw9IiMyYzNlNTAiPlRvdGFsOjwvdGV4dD4KICA8dGV4dCB4PSI2ODAiIHk9IjU3MCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjE2IiBmb250LXdlaWdodD0iYm9sZCIgZmlsbD0iIzJjM2U1MCI+JDk0NC4wMDwvdGV4dD4KCiAgPCEtLSBQYXltZW50IFRlcm1zIC0tPgogIDx0ZXh0IHg9IjQwIiB5PSI2NDAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNiIgZm9udC13ZWlnaHQ9ImJvbGQiIGZpbGw9IiMyYzNlNTAiPlBheW1lbnQgVGVybXM8L3RleHQ+CiAgPHRleHQgeD0iNDAiIHk9IjY3MCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjE0IiBmaWxsPSIjMzQ0OTVlIj5QYXltZW50IGlzIGR1ZSB3aXRoaW4gMzAgZGF5czwvdGV4dD4KICA8dGV4dCB4PSI0MCIgeT0iNjkwIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMTQiIGZpbGw9IiMzNDQ5NWUiPlBsZWFzZSBpbmNsdWRlIGludm9pY2UgbnVtYmVyIG9uIHBheW1lbnQ8L3RleHQ+CgogIDwhLS0gQmFuayBEZXRhaWxzIC0tPgogIDx0ZXh0IHg9IjQwIiB5PSI3MzAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNiIgZm9udC13ZWlnaHQ9ImJvbGQiIGZpbGw9IiMyYzNlNTAiPkJhbmsgRGV0YWlsczwvdGV4dD4KICA8dGV4dCB4PSI0MCIgeT0iNzYwIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMTQiIGZpbGw9IiMzNDQ5NWUiPkJhbms6IEJhbmsgb2YgR2VvcmdpYTwvdGV4dD4KICA8dGV4dCB4PSI0MCIgeT0iNzgwIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMTQiIGZpbGw9IiMzNDQ5NWUiPklCQU46IEdFMTIzNDU2Nzg5MDEyMzQ1Njc4PC90ZXh0PgogIDx0ZXh0IHg9IjQwIiB5PSI4MDAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNCIgZmlsbD0iIzM0NDk1ZSI+U1dJRlQ6IEJBR0FHRTIyPC90ZXh0PgoKICA8IS0tIEZvb3RlciAtLT4KICA8bGluZSB4MT0iNDAiIHkxPSI5MDAiIHgyPSI3NjAiIHkyPSI5MDAiIHN0cm9rZT0iIzJjM2U1MCIgc3Ryb2tlLXdpZHRoPSIxIi8+CiAgPHRleHQgeD0iNDAiIHk9IjkzMCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjEyIiBmaWxsPSIjN2Y4YzhkIj5UaGFuayB5b3UgZm9yIGNob29zaW5nIEdydXp5YSBBZHZlbnR1cmUgT3V0Zml0dGVyczwvdGV4dD4KICA8dGV4dCB4PSI0MCIgeT0iOTUwIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMTIiIGZpbGw9IiM3ZjhjOGQiPnd3dy5ncnV6eWFhZHZlbnR1cmVzLmNvbTwvdGV4dD4KPC9zdmc+Cg==",
            ),
            Filename: payabli.String(
                "logo.jpg",
            ),
            Ftype: payabli.FileContentFtypeJpg.Ptr(),
            Furl: payabli.String(
                "",
            ),
        },
        RedirectAfterApprove: payabli.Bool(
            true,
        ),
        RedirectAfterApproveUrl: payabli.String(
            "https://example.com/success",
        ),
    },
}
client.PaymentLink.AddPayLinkFromInvoice(
    context.TODO(),
    23548884,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idInvoice:** `int` — Invoice ID
    
</dd>
</dl>

<dl>
<dd>

**amountFixed:** `*bool` — Indicates whether customer can modify the payment amount. A value of `true` means the amount isn't modifiable, a value `false` means the payor can modify the amount to pay.
    
</dd>
</dl>

<dl>
<dd>

**mail2:** `*string` — List of recipient email addresses. When there is more than one, separate them by a semicolon (;).
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**contactUs:** `*payabli.ContactElement` — Contact us section of payment link page. If omitted, this block is enabled at display order 11.
    
</dd>
</dl>

<dl>
<dd>

**invoices:** `*payabli.InvoiceElement` — Invoices section of payment link page. Required. Omitting it returns a `400` error with code `7045`.
    
</dd>
</dl>

<dl>
<dd>

**logo:** `*payabli.Element` — Logo section of payment link page. If omitted, this block is enabled at display order 1, and the logo image is resolved from the paypoint's entry logo.
    
</dd>
</dl>

<dl>
<dd>

**messageBeforePaying:** `*payabli.LabelElement` — Message section of payment link page. If omitted, this block is enabled at display order 5.
    
</dd>
</dl>

<dl>
<dd>

**notes:** `*payabli.NoteElement` — Notes section of payment link page. If omitted, this block is enabled at display order 10.
    
</dd>
</dl>

<dl>
<dd>

**page:** `*payabli.PageElement` — Page header section of payment link page. If omitted, this block is enabled at display order 2.
    
</dd>
</dl>

<dl>
<dd>

**paymentButton:** `*payabli.LabelElement` — Payment button section of payment link page. If omitted, this block is enabled at display order 6, with the label "Pay Now".
    
</dd>
</dl>

<dl>
<dd>

**paymentMethods:** `*payabli.MethodElement` — Payment methods section of payment link page. If omitted, this block is enabled at display order 3, with all payment methods enabled except RDC.
    
</dd>
</dl>

<dl>
<dd>

**payor:** `*payabli.PayorElement` — Customer/Payor section of payment link page
    
</dd>
</dl>

<dl>
<dd>

**review:** `*payabli.HeaderElement` — Review section of payment link page. If omitted, this block is enabled at display order 4.
    
</dd>
</dl>

<dl>
<dd>

**settings:** `*payabli.PagelinkSetting` — Settings section of payment link page. If omitted, defaults are applied, including page color `#10a0e3` and language `en`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentLink.AddPayLinkFromBill(BillId, request) -> *payabli.PayabliApiResponsePaymentLinks</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates a payment link for a bill from the bill ID. The vendor receives a secure page where they can select their preferred payment method (ACH, virtual card, or check) and complete the payment.

You can't generate a payment link for a recurring bill (`mode` is `1`), because its autopay pays it. The request returns `400`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.PayLinkDataBill{
    Mail2: payabli.String(
        "jo@example.com; ceo@example.com",
    ),
    Body: &payabli.PaymentPageRequestBodyOut{
        ContactUs: &payabli.ContactElement{
            EmailLabel: payabli.String(
                "Email",
            ),
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Contact Us",
            ),
            Order: payabli.Int(
                0,
            ),
            PaymentIcons: payabli.Bool(
                true,
            ),
            PhoneLabel: payabli.String(
                "Phone",
            ),
        },
        Logo: &payabli.Element{
            Enabled: payabli.Bool(
                true,
            ),
            Order: payabli.Int(
                0,
            ),
        },
        MessageBeforePaying: &payabli.LabelElement{
            Enabled: payabli.Bool(
                true,
            ),
            Label: payabli.String(
                "Please review your payment details",
            ),
            Order: payabli.Int(
                0,
            ),
        },
        Notes: &payabli.NoteElement{
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Additional Notes",
            ),
            Order: payabli.Int(
                0,
            ),
            Placeholder: payabli.String(
                "Enter any additional notes here",
            ),
            Value: payabli.String(
                "",
            ),
        },
        Page: &payabli.PageElement{
            Description: payabli.String(
                "Get paid securely",
            ),
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Payment Page",
            ),
            Order: payabli.Int(
                0,
            ),
        },
        PaymentButton: &payabli.LabelElement{
            Enabled: payabli.Bool(
                true,
            ),
            Label: payabli.String(
                "Pay Now",
            ),
            Order: payabli.Int(
                0,
            ),
        },
        PaymentMethods: &payabli.MethodElementOut{
            AllMethodsChecked: payabli.Bool(
                true,
            ),
            AllowMultipleMethods: payabli.Bool(
                true,
            ),
            DefaultMethod: payabli.String(
                "vcard",
            ),
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Payment Methods",
            ),
            Methods: &payabli.MethodsListOut{
                Ach: payabli.Bool(
                    true,
                ),
                Check: payabli.Bool(
                    true,
                ),
                Vcard: payabli.Bool(
                    true,
                ),
            },
            Order: payabli.Int(
                0,
            ),
            ShowPreviewVirtualCard: payabli.Bool(
                true,
            ),
        },
        Review: &payabli.HeaderElement{
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Review Payment",
            ),
            Order: payabli.Int(
                0,
            ),
        },
        Settings: &payabli.PagelinkSetting{
            Color: payabli.String(
                "#000000",
            ),
            Language: payabli.String(
                "en",
            ),
        },
    },
}
client.PaymentLink.AddPayLinkFromBill(
    context.TODO(),
    54323,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**billId:** `int` — The Payabli ID for the bill.
    
</dd>
</dl>

<dl>
<dd>

**amountFixed:** `*bool` — Indicates whether customer can modify the payment amount. A value of `true` means the amount isn't modifiable, a value `false` means the payor can modify the amount to pay.
    
</dd>
</dl>

<dl>
<dd>

**mail2:** `*string` — List of recipient email addresses. When there is more than one, separate them by a semicolon (;).
    
</dd>
</dl>

<dl>
<dd>

**expirationDate:** `*string` 

The date the payment link expires, in `YYYY-MM-DD` format. It must be
after today (UTC), or the request fails with `Expiration date must be
in the future.` The link expires at the start of that day, so a vendor can
use it through the day before. To keep a link open through a given
day, set `expirationDate` to the day after.

If you leave it out and Payabli emails the link, Payabli sets the
link to expire 30 days after the send. If
you leave it out and Payabli never emails the link, the link doesn't
expire.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.PaymentPageRequestBodyOut` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentLink.DeletePayLinkFromId(PayLinkId) -> *payabli.PayabliApiResponsePaymentLinks</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a payment link by ID. Deleting is permanent.

For a vendor payment link, deleting it also removes the link from its
bill, if the bill is still active or approved, so you can create a new
payment link for that bill. Sending `status: Deleted` to
`PATCH /PaymentLink/out/{paylinkId}` does the same thing. To stop a
vendor payment link but keep it on the bill, cancel it instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.PaymentLink.DeletePayLinkFromId(
    context.TODO(),
    "2325-XXXXXXX-90b1-4598-b6c7-44cdcbf495d7-1234",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**payLinkId:** `string` — ID for the payment link.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentLink.GetPayLinkFromId(PaylinkId) -> *payabli.GetPayLinkFromIdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a payment link by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.PaymentLink.GetPayLinkFromId(
    context.TODO(),
    "2325-XXXXXXX-90b1-4598-b6c7-44cdcbf495d7-1234",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paylinkId:** `string` — ID for payment link
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentLink.PushPayLinkFromId(PayLinkId, request) -> *payabli.PayabliApiResponsePaymentLinks</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send a payment link to the specified email addresses or phone numbers.

Requires a token with the `paymentlink_create` or
`vendorpaymentlink_create` permission. A token without either one,
including a public token or a payment link temporary token, gets
`403 Forbidden` with an empty response body.

A payment link can be sent up to 5 times in 24 hours, counted from
the first send. Sends through the send and push endpoints share this
limit, and only sends that go out count toward it. Further sends
return `429 Too Many Requests` until the 24-hour window ends.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.PushPayLinkRequest{
    Sms: &payabli.PushPayLinkRequestSms{},
}
client.PaymentLink.PushPayLinkFromId(
    context.TODO(),
    "2325-XXXXXXX-90b1-4598-b6c7-44cdcbf495d7-1234",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**payLinkId:** `string` — ID for the payment link.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.PushPayLinkRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentLink.RefreshPayLinkFromId(PayLinkId) -> *payabli.PayabliApiResponsePaymentLinks</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Refresh a payment link's content after an update.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RefreshPayLinkFromIdRequest{}
client.PaymentLink.RefreshPayLinkFromId(
    context.TODO(),
    "2325-XXXXXXX-90b1-4598-b6c7-44cdcbf495d7-1234",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**payLinkId:** `string` — ID for the payment link.
    
</dd>
</dl>

<dl>
<dd>

**amountFixed:** `*bool` — Indicates whether customer can modify the payment amount. A value of `true` means the amount isn't modifiable, a value `false` means the payor can modify the amount to pay.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentLink.SendPayLinkFromId(PayLinkId) -> *payabli.PayabliApiResponsePaymentLinks</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a payment link to the specified email addresses.

Requires a token with the `paymentlink_create` or
`vendorpaymentlink_create` permission. A token without either one,
including a public token or a payment link temporary token, gets
`403 Forbidden` with an empty response body.

A payment link can be sent up to 5 times in 24 hours, counted from
the first send. Sends through the send and push endpoints share this
limit, and only sends that go out count toward it. Further sends
return `429 Too Many Requests` until the 24-hour window ends.

For a vendor payment link:

- Payabli doesn't resend a link automatically. The link is emailed
  only when you create it with `mail2` or call this endpoint.
  `POST /PaymentLink/push/{payLinkId}` doesn't accept vendor payment
  links.
- You can't send an expired link. The request fails with `Payment
  link is expired`. Reactivate the link with a new `expirationDate`
  through `PATCH /PaymentLink/out/{paylinkId}`, then send it.
- If the link has no expiration date, sending it sets the link to
  expire 30 days after the send. Sending
  doesn't change an expiration date that's still in the future.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.SendPayLinkFromIdRequest{
    Mail2: payabli.String(
        "jo@example.com; ceo@example.com",
    ),
}
client.PaymentLink.SendPayLinkFromId(
    context.TODO(),
    "2325-XXXXXXX-90b1-4598-b6c7-44cdcbf495d7-1234",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**payLinkId:** `string` — ID for the payment link.
    
</dd>
</dl>

<dl>
<dd>

**attachfile:** `*bool` — When `true`, attaches a PDF version of invoice to the email.
    
</dd>
</dl>

<dl>
<dd>

**mail2:** `*string` — List of recipient email addresses. When there is more than one, separate them by a semicolon (;).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentLink.UpdatePayLinkFromId(PayLinkId, request) -> *payabli.PayabliApiResponsePaymentLinks</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a payment link's details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.PayLinkUpdateData{
    Notes: &payabli.NoteElement{
        Enabled: payabli.Bool(
            true,
        ),
        Header: payabli.String(
            "Additional Notes",
        ),
        Order: payabli.Int(
            0,
        ),
        Placeholder: payabli.String(
            "Enter any additional notes here",
        ),
        Value: payabli.String(
            "",
        ),
    },
    PaymentButton: &payabli.LabelElement{
        Enabled: payabli.Bool(
            true,
        ),
        Label: payabli.String(
            "Pay Now",
        ),
        Order: payabli.Int(
            0,
        ),
    },
}
client.PaymentLink.UpdatePayLinkFromId(
    context.TODO(),
    "2325-XXXXXXX-90b1-4598-b6c7-44cdcbf495d7-1234",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**payLinkId:** `string` — ID for the payment link.
    
</dd>
</dl>

<dl>
<dd>

**contactUs:** `*payabli.ContactElement` — ContactUs section of payment link page
    
</dd>
</dl>

<dl>
<dd>

**logo:** `*payabli.Element` — Logo section of payment link page
    
</dd>
</dl>

<dl>
<dd>

**messageBeforePaying:** `*payabli.LabelElement` — Message section of payment link page
    
</dd>
</dl>

<dl>
<dd>

**notes:** `*payabli.NoteElement` — Notes section of payment link page
    
</dd>
</dl>

<dl>
<dd>

**page:** `*payabli.PageElement` — Page header section of payment link page
    
</dd>
</dl>

<dl>
<dd>

**paymentButton:** `*payabli.LabelElement` — Payment button section of payment link page
    
</dd>
</dl>

<dl>
<dd>

**paymentMethods:** `*payabli.MethodElement` — Payment methods section of payment link page
    
</dd>
</dl>

<dl>
<dd>

**review:** `*payabli.HeaderElement` — Review section of payment link page
    
</dd>
</dl>

<dl>
<dd>

**settings:** `*payabli.PagelinkSetting` — Settings section of payment link page
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentLink.AddPayLinkFromBillLotNumber(LotNumber, request) -> *payabli.PayabliApiResponsePaymentLinks</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates a vendor payment link for a specific bill lot number. This allows you to pay all bills with the same lot number for a vendor with a single payment link.

The link leaves out recurring bills (`mode` is `1`), because their autopays pay them.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.PayLinkDataOut{
    EntryPoint: "8cfec329267",
    VendorNumber: "VEN-123",
    Mail2: payabli.String(
        "customer@example.com; billing@example.com",
    ),
    AmountFixed: payabli.String(
        "true",
    ),
    Body: &payabli.PaymentPageRequestBodyOut{
        ContactUs: &payabli.ContactElement{
            EmailLabel: payabli.String(
                "Email",
            ),
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Contact Us",
            ),
            Order: payabli.Int(
                0,
            ),
            PaymentIcons: payabli.Bool(
                true,
            ),
            PhoneLabel: payabli.String(
                "Phone",
            ),
        },
        Logo: &payabli.Element{
            Enabled: payabli.Bool(
                true,
            ),
            Order: payabli.Int(
                0,
            ),
        },
        MessageBeforePaying: &payabli.LabelElement{
            Enabled: payabli.Bool(
                true,
            ),
            Label: payabli.String(
                "Please review your payment details",
            ),
            Order: payabli.Int(
                0,
            ),
        },
        Notes: &payabli.NoteElement{
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Additional Notes",
            ),
            Order: payabli.Int(
                0,
            ),
            Placeholder: payabli.String(
                "Enter any additional notes here",
            ),
            Value: payabli.String(
                "",
            ),
        },
        Page: &payabli.PageElement{
            Description: payabli.String(
                "Get paid securely",
            ),
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Payment Page",
            ),
            Order: payabli.Int(
                0,
            ),
        },
        PaymentButton: &payabli.LabelElement{
            Enabled: payabli.Bool(
                true,
            ),
            Label: payabli.String(
                "Pay Now",
            ),
            Order: payabli.Int(
                0,
            ),
        },
        PaymentMethods: &payabli.MethodElementOut{
            AllMethodsChecked: payabli.Bool(
                true,
            ),
            AllowMultipleMethods: payabli.Bool(
                true,
            ),
            DefaultMethod: payabli.String(
                "vcard",
            ),
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Payment Methods",
            ),
            Methods: &payabli.MethodsListOut{
                Ach: payabli.Bool(
                    true,
                ),
                Check: payabli.Bool(
                    true,
                ),
                Vcard: payabli.Bool(
                    true,
                ),
            },
            Order: payabli.Int(
                0,
            ),
            ShowPreviewVirtualCard: payabli.Bool(
                true,
            ),
        },
        Review: &payabli.HeaderElement{
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Review Payment",
            ),
            Order: payabli.Int(
                0,
            ),
        },
        Settings: &payabli.PagelinkSetting{
            Color: payabli.String(
                "#000000",
            ),
            Language: payabli.String(
                "en",
            ),
        },
    },
}
client.PaymentLink.AddPayLinkFromBillLotNumber(
    context.TODO(),
    "LOT-2024-001",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lotNumber:** `string` — Lot number of the bills to pay. All bills with this lot number will be included.
    
</dd>
</dl>

<dl>
<dd>

**entryPoint:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**vendorNumber:** `string` — The vendor number for the vendor being paid with this payment link.
    
</dd>
</dl>

<dl>
<dd>

**mail2:** `*string` — List of recipient email addresses. When there is more than one, separate them by a semicolon (;).
    
</dd>
</dl>

<dl>
<dd>

**amountFixed:** `*string` — Indicates whether customer can modify the payment amount. A value of `true` means the amount isn't modifiable, a value `false` means the payor can modify the amount to pay.
    
</dd>
</dl>

<dl>
<dd>

**expirationDate:** `*string` 

The date the payment link expires, in `YYYY-MM-DD` format. It must be
after today (UTC), or the request fails with `Expiration date must be
in the future.` The link expires at the start of that day, so a vendor can
use it through the day before. To keep a link open through a given
day, set `expirationDate` to the day after.

If you leave it out and Payabli emails the link, Payabli sets the
link to expire 30 days after the send. If
you leave it out and Payabli never emails the link, the link doesn't
expire.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.PaymentPageRequestBodyOut` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentLink.AddPayLinkFromBills(request) -> *payabli.PayabliApiResponsePaymentLinks</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates one vendor payment link that pays 2 to 50 bills from the
same vendor in one paypoint. The link amount is the sum of the bills'
net amounts, and the vendor page lists the bills by due date.

Every bill must be Active or Approved, have a net amount above 0, and
not already be covered by another active vendor link. Recurring bills
can't be part of a vendor link, and the vendor must be active. A bill
whose earlier vendor link has the Expired status can be included.

The request stops at the first rule a bill fails and returns HTTP
`400`. Fewer than 2 or more than 50 distinct bill IDs, a recurring
bill, and bills from different vendors return response code `0`. A
bill that doesn't exist in the paypoint or isn't Active or Approved
returns `3410`, an inactive vendor returns `3409`, and a bill already
on another active link returns `3413`. The reason is in
`responseData.explanation`.

Payabli checks the bills again each time the link is opened or sent.
If a bill was deleted or changed its status, amount, or vendor, moved
to another vendor link, or became a recurring bill, both fail with
response code `3411`. Undoing the change makes the link work again.
Otherwise, delete the link and generate a new one.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.PayLinkDataMultipleBills{
    EntryPoint: "8cfec329267",
    BillIds: []*int{
        payabli.Int(
            54323,
        ),
        payabli.Int(
            54324,
        ),
    },
    Mail2: payabli.String(
        "jo@example.com",
    ),
    Body: &payabli.PaymentPageRequestBodyOut{
        ContactUs: &payabli.ContactElement{
            EmailLabel: payabli.String(
                "Email",
            ),
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Contact Us",
            ),
            Order: payabli.Int(
                0,
            ),
            PaymentIcons: payabli.Bool(
                true,
            ),
            PhoneLabel: payabli.String(
                "Phone",
            ),
        },
        Logo: &payabli.Element{
            Enabled: payabli.Bool(
                true,
            ),
            Order: payabli.Int(
                0,
            ),
        },
        MessageBeforePaying: &payabli.LabelElement{
            Enabled: payabli.Bool(
                true,
            ),
            Label: payabli.String(
                "Please review your payment details",
            ),
            Order: payabli.Int(
                0,
            ),
        },
        Notes: &payabli.NoteElement{
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Additional Notes",
            ),
            Order: payabli.Int(
                0,
            ),
            Placeholder: payabli.String(
                "Enter any additional notes here",
            ),
            Value: payabli.String(
                "",
            ),
        },
        Page: &payabli.PageElement{
            Description: payabli.String(
                "Get paid securely",
            ),
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Payment Page",
            ),
            Order: payabli.Int(
                0,
            ),
        },
        PaymentButton: &payabli.LabelElement{
            Enabled: payabli.Bool(
                true,
            ),
            Label: payabli.String(
                "Pay Now",
            ),
            Order: payabli.Int(
                0,
            ),
        },
        PaymentMethods: &payabli.MethodElementOut{
            AllMethodsChecked: payabli.Bool(
                true,
            ),
            AllowMultipleMethods: payabli.Bool(
                true,
            ),
            DefaultMethod: payabli.String(
                "vcard",
            ),
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Payment Methods",
            ),
            Methods: &payabli.MethodsListOut{
                Ach: payabli.Bool(
                    true,
                ),
                Check: payabli.Bool(
                    true,
                ),
                Vcard: payabli.Bool(
                    true,
                ),
            },
            Order: payabli.Int(
                0,
            ),
            ShowPreviewVirtualCard: payabli.Bool(
                true,
            ),
        },
        Review: &payabli.HeaderElement{
            Enabled: payabli.Bool(
                true,
            ),
            Header: payabli.String(
                "Review Payment",
            ),
            Order: payabli.Int(
                0,
            ),
        },
        Settings: &payabli.PagelinkSetting{
            Color: payabli.String(
                "#000000",
            ),
            Language: payabli.String(
                "en",
            ),
        },
    },
}
client.PaymentLink.AddPayLinkFromBills(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entryPoint:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**billIds:** `*int` 

The Payabli IDs of the bills to pay, from 2 to 50. Repeat the
parameter for each bill, for example `?billIds=54323&billIds=54324`.
Duplicate IDs are removed before the bills are counted.
    
</dd>
</dl>

<dl>
<dd>

**mail2:** `*string` — List of recipient email addresses. When there is more than one, separate them by a semicolon (;).
    
</dd>
</dl>

<dl>
<dd>

**amountFixed:** `*bool` — Indicates whether customer can modify the payment amount. A value of `true` means the amount isn't modifiable, a value `false` means the payor can modify the amount to pay.
    
</dd>
</dl>

<dl>
<dd>

**expirationDate:** `*string` 

The date the payment link expires, in `YYYY-MM-DD` format. It must be
after today (UTC), or the request fails with `Expiration date must be
in the future.` The link expires at the start of that day, so a vendor can
use it through the day before. To keep a link open through a given
day, set `expirationDate` to the day after.

If you leave it out and Payabli emails the link, Payabli sets the
link to expire 30 days after the send. If
you leave it out and Payabli never emails the link, the link doesn't
expire.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.PaymentPageRequestBodyOut` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentLink.PatchOutPaymentLink(PaylinkId, request) -> *payabli.PayabliApiResponsePaymentLinks</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Partially updates one or more of a Pay Out payment link's content, expiration date, or status. Use this to modify the payment page configuration, extend or change the expiration, or cancel a link.

A link can only move between statuses as follows:

- `Active` can change to `Expired`, `Canceled`, or `Deleted`.
- `Expired` can change to `Active`, by sending a new `expirationDate`, or to `Deleted`.
- `Canceled` can only change to `Deleted`. Canceling is permanent, and the link stays tied to its bill.
- `Deleted` is final. Deleting removes the link from its bill, if the bill is still active or approved, the same as `DELETE /PaymentLink/{payLinkId}`.

Sending a new `expirationDate` for an expired link reactivates it to `Active`, so you don't need to send `status`. Reactivation fails if the bill already has another active payment link.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.PatchOutPaymentLinkRequest{
    ExpirationDate: payabli.String(
        "2027-06-01",
    ),
}
client.PaymentLink.PatchOutPaymentLink(
    context.TODO(),
    "2325-XXXXXXX-90b1-4598-b6c7-44cdcbf495d7-1234",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paylinkId:** `string` — ID for the payment link.
    
</dd>
</dl>

<dl>
<dd>

**billPageData:** `*payabli.PaymentPageRequestBodyOut` — Updated payment link page configuration.
    
</dd>
</dl>

<dl>
<dd>

**expirationDate:** `*string` 

New expiration date for the payment link, in `YYYY-MM-DD` format. It must be after today (UTC), or the request fails with `Expiration date must be in the future.` The link expires at the start of that day, so a vendor can use it through the day before.

Sending a new date for an expired link reactivates it to `Active`. Reactivation fails if the bill already has another active payment link. If you leave this field out, the expiration date doesn't change.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*payabli.PaymentLinkStatus` — Updated status for the payment link.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentLink.UpdatePayLinkOutFromId(PaylinkId, request) -> *payabli.PayabliApiResponsePaymentLinks</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the payment page content for a Pay Out payment link. Use this to change the branding, messaging, payment methods offered, or other page configuration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.PaymentPageRequestBodyOut{
    ContactUs: &payabli.ContactElement{
        EmailLabel: payabli.String(
            "Email",
        ),
        Enabled: payabli.Bool(
            true,
        ),
        Header: payabli.String(
            "Contact Us",
        ),
        Order: payabli.Int(
            0,
        ),
        PaymentIcons: payabli.Bool(
            true,
        ),
        PhoneLabel: payabli.String(
            "Phone",
        ),
    },
    Logo: &payabli.Element{
        Enabled: payabli.Bool(
            true,
        ),
        Order: payabli.Int(
            0,
        ),
    },
    MessageBeforePaying: &payabli.LabelElement{
        Enabled: payabli.Bool(
            true,
        ),
        Label: payabli.String(
            "Please review your payment details",
        ),
        Order: payabli.Int(
            0,
        ),
    },
    Notes: &payabli.NoteElement{
        Enabled: payabli.Bool(
            true,
        ),
        Header: payabli.String(
            "Additional Notes",
        ),
        Order: payabli.Int(
            0,
        ),
        Placeholder: payabli.String(
            "Enter any additional notes here",
        ),
        Value: payabli.String(
            "",
        ),
    },
    Page: &payabli.PageElement{
        Description: payabli.String(
            "Get paid securely",
        ),
        Enabled: payabli.Bool(
            true,
        ),
        Header: payabli.String(
            "Payment Page",
        ),
        Order: payabli.Int(
            0,
        ),
    },
    PaymentButton: &payabli.LabelElement{
        Enabled: payabli.Bool(
            true,
        ),
        Label: payabli.String(
            "Pay Now",
        ),
        Order: payabli.Int(
            0,
        ),
    },
    PaymentMethods: &payabli.MethodElementOut{
        AllMethodsChecked: payabli.Bool(
            true,
        ),
        AllowMultipleMethods: payabli.Bool(
            true,
        ),
        DefaultMethod: payabli.String(
            "vcard",
        ),
        Enabled: payabli.Bool(
            true,
        ),
        Header: payabli.String(
            "Payment Methods",
        ),
        Methods: &payabli.MethodsListOut{
            Ach: payabli.Bool(
                true,
            ),
            Check: payabli.Bool(
                true,
            ),
            Vcard: payabli.Bool(
                true,
            ),
        },
        Order: payabli.Int(
            0,
        ),
        ShowPreviewVirtualCard: payabli.Bool(
            true,
        ),
    },
    Review: &payabli.HeaderElement{
        Enabled: payabli.Bool(
            true,
        ),
        Header: payabli.String(
            "Review Payment",
        ),
        Order: payabli.Int(
            0,
        ),
    },
    Settings: &payabli.PagelinkSetting{
        Color: payabli.String(
            "#000000",
        ),
        Language: payabli.String(
            "en",
        ),
    },
}
client.PaymentLink.UpdatePayLinkOutFromId(
    context.TODO(),
    "2325-XXXXXXX-90b1-4598-b6c7-44cdcbf495d7-1234",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paylinkId:** `string` — ID for the payment link.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.PaymentPageRequestBodyOut` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## TokenStorage
<details><summary><code>client.TokenStorage.AddMethod(request) -> *payabli.AddMethodResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Saves a payment method for reuse. This call exchanges sensitive payment information for a token that can be used to process future transactions. The `referenceId` value in the response is the `storedMethodId` to use with transactions, and the `methodId` to use when you manage the saved payment method.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.AddMethodRequest{
    Body: &payabli.RequestTokenStorage{
        CustomerData: &payabli.PayorDataRequest{
            CustomerId: payabli.Int64(
                int64(4440),
            ),
        },
        EntryPoint: payabli.String(
            "8cfec329267",
        ),
        FallbackAuth: payabli.Bool(
            true,
        ),
        FallbackAuthAmount: payabli.Int(
            100,
        ),
        MethodDescription: payabli.String(
            "Primary Visa card",
        ),
        PaymentMethod: &payabli.RequestTokenStoragePaymentMethod{
            TokenizeCard: &payabli.TokenizeCard{
                Method: "card",
                Cardcvv: payabli.String(
                    "123",
                ),
                Cardexp: "12/29",
                CardHolder: "John Doe",
                Cardnumber: "4111111111111111",
                Cardzip: payabli.String(
                    "12345",
                ),
            },
        },
        Source: payabli.String(
            "api",
        ),
    },
}
client.TokenStorage.AddMethod(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**achValidation:** `*payabli.AchValidation` — When `true`, enables real-time validation of ACH account and routing numbers. This is an add-on feature, contact Payabli for more information.
    
</dd>
</dl>

<dl>
<dd>

**createAnonymous:** `*payabli.CreateAnonymous` — When `true`, creates a saved method with no associated customer information. The token will be associated with customer information the first time it's used to make a payment. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**forceCustomerCreation:** `*payabli.ForceCustomerCreation` — When `true`, the request creates a new customer record, regardless of whether customer identifiers match an existing customer. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**temporary:** `*payabli.Temporary` — Creates a temporary, one-time-use token for the payment method that expires in 12 hours. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.RequestTokenStorage` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.TokenStorage.GetMethod(MethodId) -> *payabli.GetMethodResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves details for a saved payment method.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.GetMethodRequest{
    CardExpirationFormat: payabli.Int(
        1,
    ),
    IncludeTemporary: payabli.Bool(
        false,
    ),
}
client.TokenStorage.GetMethod(
    context.TODO(),
    "32-8877drt00045632-678",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**methodId:** `string` — The saved payment method ID.
    
</dd>
</dl>

<dl>
<dd>

**cardExpirationFormat:** `*int` 

Format for card expiration dates in the response.

Accepted values:

- 0: default, no formatting. Expiration dates are returned in the format they're saved in.

- 1: MMYY

- 2: MM/YY
    
</dd>
</dl>

<dl>
<dd>

**includeTemporary:** `*bool` — When `true`, the request will include temporary tokens in the search and return details for a matching temporary token. The default behavior searches only for permanent tokens.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.TokenStorage.UpdateMethod(MethodId, request) -> *payabli.PayabliApiResponsePaymethodDelete</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a saved payment method.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UpdateMethodRequest{
    Body: &payabli.RequestTokenStorage{
        CustomerData: &payabli.PayorDataRequest{
            CustomerId: payabli.Int64(
                int64(4440),
            ),
        },
        EntryPoint: payabli.String(
            "8cfec329267",
        ),
        FallbackAuth: payabli.Bool(
            true,
        ),
        PaymentMethod: &payabli.RequestTokenStoragePaymentMethod{
            TokenizeCard: &payabli.TokenizeCard{
                Method: "card",
                Cardcvv: payabli.String(
                    "123",
                ),
                Cardexp: "12/29",
                CardHolder: "John Doe",
                Cardnumber: "4111111111111111",
                Cardzip: payabli.String(
                    "12345",
                ),
            },
        },
    },
}
client.TokenStorage.UpdateMethod(
    context.TODO(),
    "32-8877drt00045632-678",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**methodId:** `string` — The saved payment method ID.
    
</dd>
</dl>

<dl>
<dd>

**achValidation:** `*payabli.AchValidation` — When `true`, enables real-time validation of ACH account and routing numbers. This is an add-on feature, contact Payabli for more information.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.RequestTokenStorage` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.TokenStorage.RemoveMethod(MethodId) -> *payabli.PayabliApiResponsePaymethodDelete</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a saved payment method.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.TokenStorage.RemoveMethod(
    context.TODO(),
    "32-8877drt00045632-678",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**methodId:** `string` — The saved payment method ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Paypoint
<details><summary><code>client.Paypoint.GetBasicEntry(Entry) -> *payabli.GetBasicEntryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets the basic details for a paypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Paypoint.GetBasicEntry(
    context.TODO(),
    "8cfec329267",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Paypoint.GetBasicEntryById(IdPaypoint) -> *payabli.GetBasicEntryByIdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the basic details for a paypoint by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Paypoint.GetBasicEntryById(
    context.TODO(),
    "198",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idPaypoint:** `string` — Paypoint ID. You can find this value by querying `/api/Query/paypoints/{orgId}`
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Paypoint.SaveLogo(Entry, request) -> *payabli.PayabliApiResponse00Responsedatanonobject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a paypoint logo.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.FileContent{}
client.Paypoint.SaveLogo(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.FileContent` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Paypoint.Migrate(request) -> *payabli.MigratePaypointResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Migrates a paypoint to a new parent organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.PaypointMoveRequest{
    EntryPoint: "8cfec329267",
    NewParentOrganizationId: 900123,
    NotificationRequest: &payabli.NotificationRequest{
        NotificationUrl: "https://webhook-test.yoursie.com",
        WebHeaderParameters: []*payabli.WebHeaderParameter{
            &payabli.WebHeaderParameter{
                Key: "testheader",
                Value: "1234567890",
            },
        },
    },
}
client.Paypoint.Migrate(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entryPoint:** `payabli.Entrypointfield` 
    
</dd>
</dl>

<dl>
<dd>

**newParentOrganizationId:** `int` — The ID for the paypoint's new parent organization.
    
</dd>
</dl>

<dl>
<dd>

**notificationRequest:** `*payabli.NotificationRequest` — Optional notification request object for a webhook
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Paypoint.SettingsPage(Entry) -> *payabli.SettingsQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a paypoint's basic settings like custom fields, identifiers, and invoicing settings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Paypoint.SettingsPage(
    context.TODO(),
    "8cfec329267",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Paypoint.GetEntryConfig(Entry) -> *payabli.GetEntryConfigResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets the details for a single paypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.GetEntryConfigRequest{}
client.Paypoint.GetEntryConfig(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**entrypages:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Paypoint.GetPage(Entry, Subdomain) -> *payabli.PayabliPages</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets the details for a single payment page for a paypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Paypoint.GetPage(
    context.TODO(),
    "8cfec329267",
    "pay-your-fees-1",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**subdomain:** `string` — Payment page identifier. The subdomain value is the last portion of the payment page URL. For example, in `https://paypages-sandbox.payabli.com/513823dc10/pay-your-fees-1`, the subdomain is `pay-your-fees-1`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Paypoint.RemovePage(Entry, Subdomain) -> *payabli.PayabliApiResponseGeneric2Part</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a payment page in a paypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Paypoint.RemovePage(
    context.TODO(),
    "8cfec329267",
    "pay-your-fees-1",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**subdomain:** `string` — Payment page identifier. The subdomain value is the last portion of the payment page URL. For example, in `https://paypages-sandbox.payabli.com/513823dc10/pay-your-fees-1`, the subdomain is `pay-your-fees-1`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## HostedPaymentPages
<details><summary><code>client.HostedPaymentPages.LoadPage(Entry, Subdomain) -> *payabli.PayabliPages</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Loads all of a payment page's details including `pageIdentifier` and `validationCode`. This endpoint requires an `application` API token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.HostedPaymentPages.LoadPage(
    context.TODO(),
    "8cfec329267",
    "pay-your-fees-1",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**subdomain:** `string` — Payment page identifier. The subdomain value is the last part of the payment page URL. For example, in `https://paypages-sandbox.payabli.com/513823dc10/pay-your-fees-1`, the subdomain is `pay-your-fees-1`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.HostedPaymentPages.NewPage(Entry, request) -> *payabli.PayabliApiResponse00Responsedatanonobject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new payment page for a paypoint.
Note: this operation doesn't create a new paypoint, just a payment page for an existing paypoint. Paypoints are created by the Payabli team when a boarding application is approved.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.NewPageRequest{
    IdempotencyKey: payabli.String(
        "6B29FC40-CA47-1067-B31D-00DD010662DA",
    ),
    Body: &payabli.PayabliPages{},
}
client.HostedPaymentPages.NewPage(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.PayabliPages` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.HostedPaymentPages.SavePage(Entry, Subdomain, request) -> *payabli.PayabliApiResponse00Responsedatanonobject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a payment page in a paypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.PayabliPages{}
client.HostedPaymentPages.SavePage(
    context.TODO(),
    "8cfec329267",
    "pay-your-fees-1",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**subdomain:** `string` — Payment page identifier. The subdomain value is the last part of the payment page URL. For example, in `https://paypages-sandbox.payabli.com/513823dc10/pay-your-fees-1`, the subdomain is `pay-your-fees-1`.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.PayabliPages` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## PaymentMethodDomain
<details><summary><code>client.PaymentMethodDomain.AddPaymentMethodDomain(request) -> *payabli.AddPaymentMethodDomainApiResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Add a payment method domain to an organization or paypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.AddPaymentMethodDomainRequest{
    ApplePay: &payabli.AddPaymentMethodDomainRequestApplePay{
        IsEnabled: payabli.Bool(
            true,
        ),
    },
    GooglePay: &payabli.AddPaymentMethodDomainRequestGooglePay{
        IsEnabled: payabli.Bool(
            true,
        ),
    },
    DomainName: payabli.String(
        "checkout.example.com",
    ),
    EntityId: payabli.Int64(
        int64(109),
    ),
    EntityType: payabli.String(
        "paypoint",
    ),
}
client.PaymentMethodDomain.AddPaymentMethodDomain(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**applePay:** `*payabli.AddPaymentMethodDomainRequestApplePay` — Apple Pay configuration information.
    
</dd>
</dl>

<dl>
<dd>

**googlePay:** `*payabli.AddPaymentMethodDomainRequestGooglePay` — Google Pay configuration information.
    
</dd>
</dl>

<dl>
<dd>

**domainName:** `*payabli.DomainName` 
    
</dd>
</dl>

<dl>
<dd>

**entityId:** `*payabli.EntityId` 
    
</dd>
</dl>

<dl>
<dd>

**entityType:** `*payabli.EntityType` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentMethodDomain.CascadePaymentMethodDomain(DomainId) -> *payabli.PaymentMethodDomainGeneralResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cascades a payment method domain to all child entities. All paypoints and suborganization under this parent will inherit this domain and its settings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.PaymentMethodDomain.CascadePaymentMethodDomain(
    context.TODO(),
    "pmd_b8237fa45c964d8a9ef27160cd42b8c5",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainId:** `string` — The payment method domain's ID in Payabli.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentMethodDomain.GetPaymentMethodDomain(DomainId) -> *payabli.PaymentMethodDomainApiResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the details for a payment method domain.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.PaymentMethodDomain.GetPaymentMethodDomain(
    context.TODO(),
    "pmd_b8237fa45c964d8a9ef27160cd42b8c5",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainId:** `string` — The payment method domain's ID in Payabli.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentMethodDomain.DeletePaymentMethodDomain(DomainId) -> *payabli.DeletePaymentMethodDomainResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a payment method domain. You can't delete an inherited domain, you must delete a domain at the organization level.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.PaymentMethodDomain.DeletePaymentMethodDomain(
    context.TODO(),
    "pmd_b8237fa45c964d8a9ef27160cd42b8c5",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainId:** `string` — The payment method domain's ID in Payabli.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentMethodDomain.UpdatePaymentMethodDomain(DomainId, request) -> *payabli.PaymentMethodDomainGeneralResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a payment method domain's configuration values.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UpdatePaymentMethodDomainRequest{
    ApplePay: &payabli.UpdatePaymentMethodDomainRequestWallet{
        IsEnabled: payabli.Bool(
            false,
        ),
    },
    GooglePay: &payabli.UpdatePaymentMethodDomainRequestWallet{
        IsEnabled: payabli.Bool(
            false,
        ),
    },
}
client.PaymentMethodDomain.UpdatePaymentMethodDomain(
    context.TODO(),
    "pmd_b8237fa45c964d8a9ef27160cd42b8c5",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainId:** `string` — The payment method domain's ID in Payabli.
    
</dd>
</dl>

<dl>
<dd>

**applePay:** `*payabli.UpdatePaymentMethodDomainRequestWallet` 
    
</dd>
</dl>

<dl>
<dd>

**googlePay:** `*payabli.UpdatePaymentMethodDomainRequestWallet` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentMethodDomain.ListPaymentMethodDomains() -> *payabli.ListPaymentMethodDomainsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a list of payment method domains that belong to a PSP, organization, or paypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListPaymentMethodDomainsRequest{
    EntityId: payabli.Int64(
        int64(1147),
    ),
    EntityType: payabli.String(
        "paypoint",
    ),
}
client.PaymentMethodDomain.ListPaymentMethodDomains(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entityId:** `*int64` 

Identifier for the organization or paypoint.
- For organization, provide the organization ID - For paypoint, provide the paypoint ID
    
</dd>
</dl>

<dl>
<dd>

**entityType:** `*string` 

The type of entity. Valid values:
  - organization
  - paypoint
  - psp
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — Number of records to skip. Defaults to `0`.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records for query response. Defaults to `20`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentMethodDomain.VerifyPaymentMethodDomain(DomainId) -> *payabli.PaymentMethodDomainGeneralResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Verify a new payment method domain. If verification is successful, Apple Pay is automatically activated for the domain.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.PaymentMethodDomain.VerifyPaymentMethodDomain(
    context.TODO(),
    "pmd_b8237fa45c964d8a9ef27160cd42b8c5",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainId:** `string` — The payment method domain's ID in Payabli.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Import
<details><summary><code>client.Import.ImportBills(Entry, request) -> *payabli.PayabliApiResponseImport</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Import a list of bills from a CSV file. See the [Import Guide](/developers/developer-guides/bills-add#import-bills) for more help and an example file.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ImportBillsRequest{
    File: strings.NewReader(
        "",
    ),
}
client.Import.ImportBills(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Import.ImportCustomer(Entry, request) -> *payabli.PayabliApiResponseImport</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Import a list of customers from a CSV file. See the [Import Guide](/developers/developer-guides/entities-customers#import-customers) for more help and example files.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ImportCustomerRequest{
    File: strings.NewReader(
        "",
    ),
}
client.Import.ImportCustomer(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entrypointfield` — The entrypoint identifier.
    
</dd>
</dl>

<dl>
<dd>

**replaceExisting:** `*int` — Flag indicating to replace existing customer with a new record. Possible values: 0 (do not replace), 1 (replace). Default is 0
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Import.ImportVendor(Entry, request) -> *payabli.PayabliApiResponseImport</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Import a list of vendors from a CSV file. See the [Import Guide](/developers/developer-guides/entities-vendors#import-vendors) for more help and example files.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ImportVendorRequest{
    File: strings.NewReader(
        "",
    ),
}
client.Import.ImportVendor(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entrypointfield` — The entrypoint identifier.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Query
<details><summary><code>client.Query.ListBatchDetails(Entry) -> *payabli.QueryBatchesDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of batches and their details, including settled and
unsettled transactions for a paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListBatchDetailsRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListBatchDetails(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.

**Accepted field names:**

- `settlementDate` (gt, ge, lt, le, eq, ne)
- `depositDate` (gt, ge, lt, le, eq, ne): the date the funds were deposited. A released payment matches the deposit date of the batch it's funded in, not its original batch. See [Held and released payments](/guides/pay-in-batches-funding-overview#held-and-released-payments).
- `transId`  (ne, eq, ct, nct)
- `gatewayTransId`  (ne, eq, ct, nct)
- `method`   (in, nin, eq, ne)
- `settledAmount`  (gt, ge, lt, le, eq, ne)
- `operation`    (in, nin, eq, ne)
- `source`   (in, nin, eq, ne)
- `batchNumber`  (ct, nct, eq, ne)
- `payaccountLastfour`   (nct, ct)
- `payaccountType`   (ne, eq, in, nin)
- `customerFirstname`   (ct, nct, eq, ne)
- `customerLastname`    (ct, nct, eq, ne)
- `customerName`   (ct, nct)
- `customerId`  (eq, ne)
- `customerNumber`  (ct, nct, eq, ne)
- `customerCompanyname`    (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity`    (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity`    (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId`  (eq) *mandatory when entry=org*
- `isHold` (eq, ne)
- `paypointId`  (ne, eq)
- `paypointLegal`  (ne, eq, ct, nct)
- `paypointDba`  (ne, eq, ct, nct)
- `orgName`  (ne, eq, ct, nct)
- `batchId` (ct, nct, eq, neq)
- `additional-xxx`  (ne, eq, ct, nct) where xxx is the additional field name

**Accepted comparison operators:**
- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array separated by "|"
- `nin` => not inside array separated by "|"

**Accepted parameters:**

- `limitRecord`: max number of records for query (default="20", "0" or negative value for all)
- `fromRecord`: initial record in query

Example: `settledAmount(gt)=20` returns all records with a `settledAmount` greater than 20.00.
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListBatchDetailsOrg(OrgId) -> *payabli.QueryBatchesDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of batches and their details, including settled and unsettled transactions for an organization. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListBatchDetailsOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListBatchDetailsOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.

**Accepted field names:**

- `settlementDate` (gt, ge, lt, le, eq, ne)
- `depositDate` (gt, ge, lt, le, eq, ne): the date the funds were deposited. A released payment matches the deposit date of the batch it's funded in, not its original batch. See [Held and released payments](/guides/pay-in-batches-funding-overview#held-and-released-payments).
- `transId`  (ne, eq, ct, nct)
- `gatewayTransId`  (ne, eq, ct, nct)
- `method`   (in, nin, eq, ne)
- `settledAmount`  (gt, ge, lt, le, eq, ne)
- `operation`    (in, nin, eq, ne)
- `source`   (in, nin, eq, ne)
- `batchNumber`  (ct, nct, eq, ne)
- `payaccountLastfour`   (nct, ct)
- `payaccountType`   (ne, eq, in, nin)
- `customerFirstname`   (ct, nct, eq, ne)
- `customerLastname`    (ct, nct, eq, ne)
- `customerName`   (ct, nct)
- `customerId`  (eq, ne)
- `customerNumber`  (ct, nct, eq, ne)
- `customerCompanyname`    (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity`    (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity`    (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId`  (eq) *mandatory when entry=org*
- `isHold` (eq, ne)
- `paypointId`  (ne, eq)
- `paypointLegal`  (ne, eq, ct, nct)
- `paypointDba`  (ne, eq, ct, nct)
- `orgName`  (ne, eq, ct, nct)
- `batchId` (ct, nct, eq, neq)
- `additional-xxx`  (ne, eq, ct, nct) where xxx is the additional field name

**Accepted comparison operators:**
- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array separated by "|"
- `nin` => not inside array separated by "|"

**Accepted parameters:**

- `limitRecord`: max number of records for query (default="20", "0" or negative value for all)
- `fromRecord`: initial record in query

Example: `settledAmount(gt)=20` returns all records with a `settledAmount` greater than 20.00.
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListBatches(Entry) -> *payabli.QueryBatchesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of batches for a paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListBatchesRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListBatches(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.

**Accepted field names:**

- `batchDate` (gt, ge, lt, le, eq, ne)
- `batchNumber` (ne, eq)
- `method` (in, nin, eq, ne)
- `connectorName` (ne, eq, ct, nct)
- `batchAmount` (gt, ge, lt, le, eq, ne)
- `feeBatchAmount` (gt, ge, lt, le, eq, ne)
- `netBatchAmount` (gt, ge, lt, le, eq, ne)
- `releaseAmount` (gt, ge, lt, le, eq, ne)
- `heldAmount` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `paypointId` (ne, eq)
- `externalPaypointID` (ct, nct, eq, ne)
- `expectedDepositDate` (gt, ge, lt, le, eq, ne)
- `depositDate` (gt, ge, lt, le, eq, ne)
- `batchRecords` (gt, ge, lt, le, eq, ne)
- `transferId` (ne, eq)
- `transferDate` (gt, ge, lt, le, eq, ne)
- `grossAmount` (gt, ge, lt, le, eq, ne)
- `chargeBackAmount` (gt, ge, lt, le, eq, ne)
- `returnedAmount` (gt, ge, lt, le, eq, ne)
- `billingFeeAmount` (gt, ge, lt, le, eq, ne)
- `thirdPartyPaidAmount` (gt, ge, lt, le, eq, ne)
- `netFundedAmount` (gt, ge, lt, le, eq, ne)
- `adjustmentAmount` (gt, ge, lt, le, eq, ne)
- `processor` (ne, eq, ct, nct)
- `transferStatus` (ne, eq, in, nin)

**Accepted parameters:**
- `limitRecord`: max number of records for query (default="20", "0" or negative value for all)
- `fromRecord`: initial record in query

Example: `batchAmount(gt)=20` returns all records with a `batchAmount` greater than 20.00
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListBatchesOrg(OrgId) -> *payabli.QueryBatchesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of batches for an org. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListBatchesOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListBatchesOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.

**Accepted field names:**

- `batchDate` (gt, ge, lt, le, eq, ne)
- `batchNumber` (ne, eq)
- `method` (in, nin, eq, ne)
- `connectorName` (ne, eq, ct, nct)
- `batchAmount` (gt, ge, lt, le, eq, ne)
- `feeBatchAmount` (gt, ge, lt, le, eq, ne)
- `netBatchAmount` (gt, ge, lt, le, eq, ne)
- `releaseAmount` (gt, ge, lt, le, eq, ne)
- `heldAmount` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `paypointId` (ne, eq)
- `externalPaypointID` (ct, nct, eq, ne)
- `expectedDepositDate` (gt, ge, lt, le, eq, ne)
- `depositDate` (gt, ge, lt, le, eq, ne)
- `batchRecords` (gt, ge, lt, le, eq, ne)
- `transferId` (ne, eq)
- `transferDate` (gt, ge, lt, le, eq, ne)
- `grossAmount` (gt, ge, lt, le, eq, ne)
- `chargeBackAmount` (gt, ge, lt, le, eq, ne)
- `returnedAmount` (gt, ge, lt, le, eq, ne)
- `billingFeeAmount` (gt, ge, lt, le, eq, ne)
- `thirdPartyPaidAmount` (gt, ge, lt, le, eq, ne)
- `netFundedAmount` (gt, ge, lt, le, eq, ne)
- `adjustmentAmount` (gt, ge, lt, le, eq, ne)
- `processor` (ne, eq, ct, nct)
- `transferStatus` (ne, eq, in, nin)

**Accepted parameters:**
- `limitRecord`: max number of records for query (default="20", "0" or negative value for all)
- `fromRecord`: initial record in query

Example: `batchAmount(gt)=20` returns all records with a `batchAmount` greater than 20.00
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListBatchesOut(Entry) -> *payabli.QueryBatchesOutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of MoneyOut batches for a paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListBatchesOutRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListBatchesOut(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query. See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.

**Accepted field names**:

- `batchDate` (gt, ge, lt, le, eq, ne)
- `transferDate` (gt, ge, lt, le, eq, ne)
- `batchNumber` (ne, eq)
- `batchAmount` (gt, ge, lt, le, eq, ne)
- `parentOrgId` (ne, eq, nin, in)
- `status` (in, nin, eq, ne)
- `orgId` (eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `paypointId` (ne, eq)
- `externalPaypointID` (ct, nct, eq, ne)
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListBatchesOutOrg(OrgId) -> *payabli.QueryBatchesOutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of MoneyOut batches for an org. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListBatchesOutOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListBatchesOutOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.

**Accepted field names**:

- `batchDate` (gt, ge, lt, le, eq, ne)
- `transferDate` (gt, ge, lt, le, eq, ne)
- `batchNumber` (ne, eq)
- `batchAmount` (gt, ge, lt, le, eq, ne)
- `parentOrgId` (ne, eq, nin, in)
- `status` (in, nin, eq, ne)
- `orgId` (eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `paypointId` (ne, eq)
- `externalPaypointID` (ct, nct, eq, ne)
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListChargebacks(Entry) -> *payabli.QueryChargebacksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a list of chargebacks and returned transactions for a paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListChargebacksRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListChargebacks(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `chargebackDate` (gt, ge, lt, le, eq, ne)
- `transId`  (ne, eq, ct, nct)
- `method`   (in, nin, eq, ne)
- `amount`  (gt, ge, lt, le, eq, ne): the chargeback or return's own amount (the top-level `netAmount` in the response), unlike `netAmount`, which matches the original transaction's net
- `totalAmount`  (gt, ge, lt, le, eq, ne): the original transaction's gross amount, including service and pending fees (`transaction.totalAmount` in the response)
- `netAmount`  (gt, ge, lt, le, eq, ne)
- `reasonCode`   (in, nin, eq, ne)
- `reason`  (ct, nct, eq, ne)
- `replyDate` (gt, ge, lt, le, eq, ne)
- `replyBy` (gt, ge, lt, le, eq, ne): alias of `replyDate`, matching the `replyBy` field in the response
- `caseNumber`  (ct, nct, eq, ne)
- `status`   (in, nin, eq, ne)
- `accountType`   (in, nin, eq, ne)
- `payaccountLastfour`   (nct, ct)
- `payaccountType`   (ne, eq, in, nin)
- `customerFirstname`   (ct, nct, eq, ne)
- `customerLastname`    (ct, nct, eq, ne)
- `customerName`   (ct, nct)
- `customerId`  (eq, ne)
- `customerNumber`  (ct, nct, eq, ne)
- `customerCompanyname`    (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity`    (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity`    (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId`  (eq) *mandatory when entry=org*
- `paypointId`  (ne, eq)
- `paypointLegal`  (ne, eq, ct, nct)
- `paypointDba`  (ne, eq, ct, nct)
- `orgName`  (ne, eq, ct, nct)
- `additional-xxx`  (ne, eq, ct, nct) where xxx is the additional field name

**Accepted comparison operators - enclosed between parentheses:**
- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array separated by "|"
- `nin` => not inside array separated by "|"

**Accepted parameters:**
- `limitRecord`: max number of records for query (default="20", "0" or negative value for all)
- `fromRecord`: initial record in query

Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`. For this endpoint, you can also sort by `amount` and `totalAmount`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListChargebacksOrg(OrgId) -> *payabli.QueryChargebacksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of chargebacks and returned transactions for an org. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListChargebacksOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListChargebacksOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info> See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**

- `chargebackDate` (gt, ge, lt, le, eq, ne)
- `transId`  (ne, eq, ct, nct)
- `method`   (in, nin, eq, ne)
- `amount`  (gt, ge, lt, le, eq, ne): the chargeback or return's own amount (the top-level `netAmount` in the response), unlike `netAmount`, which matches the original transaction's net
- `totalAmount`  (gt, ge, lt, le, eq, ne): the original transaction's gross amount, including service and pending fees (`transaction.totalAmount` in the response)
- `netAmount`  (gt, ge, lt, le, eq, ne)
- `reasonCode`   (in, nin, eq, ne)
- `reason`  (ct, nct, eq, ne)
- `replyDate` (gt, ge, lt, le, eq, ne)
- `replyBy` (gt, ge, lt, le, eq, ne): alias of `replyDate`, matching the `replyBy` field in the response
- `caseNumber`  (ct, nct, eq, ne)
- `status`   (in, nin, eq, ne)
- `accountType`   (in, nin, eq, ne)
- `payaccountLastfour`   (nct, ct)
- `payaccountType`   (ne, eq, in, nin)
- `customerFirstname`   (ct, nct, eq, ne)
- `customerLastname`    (ct, nct, eq, ne)
- `customerName`   (ct, nct)
- `customerId`  (eq, ne)
- `customerNumber`  (ct, nct, eq, ne)
- `customerCompanyname`    (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity`    (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity`    (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId`  (eq) *mandatory when entry=org*
- `paypointId`  (ne, eq)
- `paypointLegal`  (ne, eq, ct, nct)
- `paypointDba`  (ne, eq, ct, nct)
- `orgName`  (ne, eq, ct, nct)
- `additional-xxx`  (ne, eq, ct, nct) where xxx is the additional field name

**Accepted comparison operators - enclosed between parentheses:**

- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array separated by "|"
- `nin` => not inside array separated by "|"

**Accepted parameters:**
- `limitRecord`: max number of records for query (default="20", "0" or negative value for all)
- `fromRecord`: initial record in query

Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`. For this endpoint, you can also sort by `amount` and `totalAmount`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListCustomers(Entry) -> *payabli.QueryCustomerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a list of customers for a paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListCustomersRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListCustomers(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more details.

**Accepted field names:**

- `createdDate` (gt, ge, lt, le, eq, ne)
- `customernumber` (ne, eq, ct, nct)
- `firstname` (ne, eq, ct, nct)
- `lastname` (ne, eq, ct, nct)
- `name` (ct, nct)
- `address` (ne, eq, ct, nct)
- `city` (ne, eq, ct, nct)
- `country` (ne, eq, ct, nct)
- `zip` (ne, eq, ct, nct)
- `state` (ne, eq, ct, nct)
- `shippingaddress` (ne, eq, ct, nct)
- `shippingcity` (ne, eq, ct, nct)
- `shippingcountry` (ne, eq, ct, nct)
- `shippingzip` (ne, eq, ct, nct)
- `shippingstate` (ne, eq, ct, nct)
- `phone` (ne, eq, ct, nct)
- `email` (ne, eq, ct, nct)
- `company` (ne, eq, ct, nct)
- `username` (ne, eq, ct, nct)
- `balance` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name
- `orgId` (eq) *mandatory when entry=org*
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)

**Accepted comparison operators:**

- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array separated by "|"
- `nin` => not inside array separated by "|"

**Accepted parameters:**
- `limitRecord`: Max number of records for query (default="20", "0" or negative value for all)
- `fromRecord`: Initial record in query

**Example Usage:**
`balance(gt)=20` will return all records with a balance greater than 20.00.
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListCustomersOrg(OrgId) -> *payabli.QueryCustomerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a list of customers for an org. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListCustomersOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListCustomersOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more details.

**Accepted field names:**

- `createdDate` (gt, ge, lt, le, eq, ne)
- `customernumber` (ne, eq, ct, nct)
- `firstname` (ne, eq, ct, nct)
- `lastname` (ne, eq, ct, nct)
- `name` (ct, nct)
- `address` (ne, eq, ct, nct)
- `city` (ne, eq, ct, nct)
- `country` (ne, eq, ct, nct)
- `zip` (ne, eq, ct, nct)
- `state` (ne, eq, ct, nct)
- `shippingaddress` (ne, eq, ct, nct)
- `shippingcity` (ne, eq, ct, nct)
- `shippingcountry` (ne, eq, ct, nct)
- `shippingzip` (ne, eq, ct, nct)
- `shippingstate` (ne, eq, ct, nct)
- `phone` (ne, eq, ct, nct)
- `email` (ne, eq, ct, nct)
- `company` (ne, eq, ct, nct)
- `username` (ne, eq, ct, nct)
- `balance` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name
- `orgId` (eq) *mandatory when entry=org*
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)

**Accepted comparison operators:**

- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array separated by "|"
- `nin` => not inside array separated by "|"

**Accepted parameters:**
- `limitRecord`: Max number of records for query (default="20", "0" or negative value for all)
- `fromRecord`: Initial record in query

**Example Usage:**
`balance(gt)=20` will return all records with a balance greater than 20.00.
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListDevices(Entry) -> *payabli.QueryDeviceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of cloud and AXIUM devices for a single paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response. This endpoint requires the `pos_read` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListDevicesRequest{
    FromRecord: payabli.Int(
        0,
    ),
    LimitRecord: payabli.Int(
        20,
    ),
    SortBy: payabli.String(
        "desc(createdDate)",
    ),
}
client.Query.ListDevices(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` 

Export format for file downloads. When specified, returns data as a
file instead of JSON. An export includes every matching record and
ignores `fromRecord`. If more than 30,000 records match, or you send
a `limitRecord` above 30,000, the request returns `400`.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` 

Max number of records to return for the query. Defaults to 20. Use
`0` or a negative value to return all matching records. A value that
isn't an integer returns `400`.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter
the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/devices/8cfec329267?parameters=status=1&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/devices/8cfec329267?status=1&limitRecord=20
</Info>

See [Filters and Conditions
Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference)
for more information.

**Accepted field names:**


- `deviceId` (eq, ne, ct, nct)

- `serialNumber` (eq, ne, ct, nct)

- `friendlyName` (eq, ne, ct, nct)

- `description` (eq, ne, ct, nct)

- `model` (eq, ne, ct, nct)

- `make` (eq, ne, ct, nct)

- `macAddress` (eq, ne, ct, nct)

- `registrationCode` (eq, ne, ct, nct)

- `status` (eq, ne, in, nin). Accepts the `deviceStatus` values: `0` (Inactive), `1` (Active), `2` (Pending), `3` (Superseded), `4` (Unregistering), or `5` (Unregistered). You can also send the status name, such as `status=Active`, in any letter case. Use `status=1` to return active devices, which are registered and eligible to process transactions. Active devices can be `online`, `busy`, or `offline`, so check each record's `operationalStatus` for `online` before you send a transaction.

- `deviceType` (eq, ne, in, nin). Accepts `0` (`None`), `1` (`SemiIntegrated`), `2` (`Standalone`), or `3` (`Softpos`). You can also send the type name, such as `deviceType=Standalone`.

- `deviceOs` (eq, ne, in, nin). Accepts `0` (None), `1` (iOS), or `2` (Android).

- `appVersion` (eq, ne, ct, nct)

- `osVersion` (eq, ne, ct, nct)

- `activationAttempts` (eq, ne, gt, ge, lt, le)

- `createdDate` (gt, ge, lt, le, eq, ne)

- `updatedDate` (gt, ge, lt, le, eq, ne)

- `lastHealthCheck` (gt, ge, lt, le, eq, ne)

- `activationExpiry` (gt, ge, lt, le, eq, ne). This filter corresponds to the `activationCodeExpiry` response field.

- `paypointId` (eq, ne)

- `paypointDba` (eq, ne, ct, nct)

- `paypointLegal` (eq, ne, ct, nct)

- `paypointEntry` (eq, ne, ct, nct)

- `externalPaypointId` (eq, ne, ct, nct)

- `parentOrgId` (eq, ne)

- `parentOrgName` (eq, ne, ct, nct)

- `paypointLogo` (eq, ne, ct, nct)

- `parentOrgLogo` (eq, ne, ct, nct)

- `transactionCount` (eq, ne, gt, ge, lt, le)

- `volumeProcessed` (eq, ne, gt, ge, lt, le)


**Accepted comparison operators:**

- `eq` or empty => equal

- `gt` => greater than

- `ge` => greater or equal

- `lt` => less than

- `le` => less or equal

- `ne` => not equal

- `ct` => contains

- `nct` => not contains

- `in` => inside array

- `nin` => not inside array
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` 

The field name to use for sorting results. Use `desc(field_name)` to
sort descending by `field_name`, and use `asc(field_name)` to sort
ascending by `field_name`. Use a filter field name, such as
`createdDate`, not a response field name, such as `createdAt`. The
query ignores a field name it doesn't recognize.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListDevicesOrg(OrgId) -> *payabli.QueryDeviceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of cloud and AXIUM devices for a single organization. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response. This endpoint requires the `pos_read` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListDevicesOrgRequest{
    FromRecord: payabli.Int(
        0,
    ),
    LimitRecord: payabli.Int(
        20,
    ),
    SortBy: payabli.String(
        "desc(createdDate)",
    ),
}
client.Query.ListDevicesOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` 

Export format for file downloads. When specified, returns data as a
file instead of JSON. An export includes every matching record and
ignores `fromRecord`. If more than 30,000 records match, or you send
a `limitRecord` above 30,000, the request returns `400`.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` 

Max number of records to return for the query. Defaults to 20. Use
`0` or a negative value to return all matching records. A value that
isn't an integer returns `400`.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter
the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/devices/org/900123?parameters=status=1&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/devices/org/900123?status=1&limitRecord=20
</Info>

See [Filters and Conditions
Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference)
for more information.

**Accepted field names:**


- `deviceId` (eq, ne, ct, nct)

- `serialNumber` (eq, ne, ct, nct)

- `friendlyName` (eq, ne, ct, nct)

- `description` (eq, ne, ct, nct)

- `model` (eq, ne, ct, nct)

- `make` (eq, ne, ct, nct)

- `macAddress` (eq, ne, ct, nct)

- `registrationCode` (eq, ne, ct, nct)

- `status` (eq, ne, in, nin). Accepts the `deviceStatus` values: `0` (Inactive), `1` (Active), `2` (Pending), `3` (Superseded), `4` (Unregistering), or `5` (Unregistered). You can also send the status name, such as `status=Active`, in any letter case. Use `status=1` to return active devices, which are registered and eligible to process transactions. Active devices can be `online`, `busy`, or `offline`, so check each record's `operationalStatus` for `online` before you send a transaction.

- `deviceType` (eq, ne, in, nin). Accepts `0` (`None`), `1` (`SemiIntegrated`), `2` (`Standalone`), or `3` (`Softpos`). You can also send the type name, such as `deviceType=Standalone`.

- `deviceOs` (eq, ne, in, nin). Accepts `0` (None), `1` (iOS), or `2` (Android).

- `appVersion` (eq, ne, ct, nct)

- `osVersion` (eq, ne, ct, nct)

- `activationAttempts` (eq, ne, gt, ge, lt, le)

- `createdDate` (gt, ge, lt, le, eq, ne)

- `updatedDate` (gt, ge, lt, le, eq, ne)

- `lastHealthCheck` (gt, ge, lt, le, eq, ne)

- `activationExpiry` (gt, ge, lt, le, eq, ne). This filter corresponds to the `activationCodeExpiry` response field.

- `paypointId` (eq, ne)

- `paypointDba` (eq, ne, ct, nct)

- `paypointLegal` (eq, ne, ct, nct)

- `paypointEntry` (eq, ne, ct, nct)

- `externalPaypointId` (eq, ne, ct, nct)

- `parentOrgId` (eq, ne)

- `parentOrgName` (eq, ne, ct, nct)

- `paypointLogo` (eq, ne, ct, nct)

- `parentOrgLogo` (eq, ne, ct, nct)

- `transactionCount` (eq, ne, gt, ge, lt, le)

- `volumeProcessed` (eq, ne, gt, ge, lt, le)


**Accepted comparison operators:**

- `eq` or empty => equal

- `gt` => greater than

- `ge` => greater or equal

- `lt` => less than

- `le` => less or equal

- `ne` => not equal

- `ct` => contains

- `nct` => not contains

- `in` => inside array

- `nin` => not inside array
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` 

The field name to use for sorting results. Use `desc(field_name)` to
sort descending by `field_name`, and use `asc(field_name)` to sort
ascending by `field_name`. Use a filter field name, such as
`createdDate`, not a response field name, such as `createdAt`. The
query ignores a field name it doesn't recognize.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListDeviceOrders(Entry) -> *payabli.QueryDeviceOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of device orders for a single paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.

This endpoint requires the `deviceorder_read` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListDeviceOrdersRequest{
    LimitRecord: payabli.Int(
        5,
    ),
}
client.Query.ListDeviceOrders(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter
the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/deviceOrders/8cfec329267?parameters=status(in)=Paid|Dispatched&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/deviceOrders/8cfec329267?status(in)=Paid|Dispatched&limitRecord=20
</Info>

See [Filters and Conditions
Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference)
for more information.

**Accepted field names:**

- `status` (eq, ne, ct, nct, in, nin)

- `paymentStatus` (eq, ne, ct, nct, in, nin)

- `orderNumber` (eq, ne, ct, nct, in, nin)

- `organizationId` (eq, ne, gt, ge, lt, le, in, nin)

- `paypointId` (eq, ne, gt, ge, lt, le, in, nin)

- `organizationName` (eq, ne, ct, nct, in, nin)

- `paypointName` (eq, ne, ct, nct, in, nin)

- `entryName` (eq, ne, ct, nct, in, nin)

- `trackingNumber` (eq, ne, ct, nct, in, nin)

- `orderDate` (gt, ge, lt, le, eq, ne)

- `deliveredAt` (gt, ge, lt, le, eq, ne)

- `total` (eq, ne, gt, ge, lt, le, in, nin)

**Accepted comparison operators:**

- `eq` or empty => equal

- `gt` => greater than

- `ge` => greater or equal

- `lt` => less than

- `le` => less or equal

- `ne` => not equal

- `ct` => contains

- `nct` => not contains

- `in` => inside array

- `nin` => not inside array
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`. Defaults to `desc(orderDate)`, newest orders first.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListDeviceOrdersOrg(OrgId) -> *payabli.QueryDeviceOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of device orders for a single organization. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.

This endpoint requires the `deviceorder_read` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListDeviceOrdersOrgRequest{
    LimitRecord: payabli.Int(
        5,
    ),
}
client.Query.ListDeviceOrdersOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter
the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/deviceOrders/org/900123?parameters=status(in)=Paid|Dispatched&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/deviceOrders/org/900123?status(in)=Paid|Dispatched&limitRecord=20
</Info>

See [Filters and Conditions
Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference)
for more information.

**Accepted field names:**

- `status` (eq, ne, ct, nct, in, nin)

- `paymentStatus` (eq, ne, ct, nct, in, nin)

- `orderNumber` (eq, ne, ct, nct, in, nin)

- `organizationId` (eq, ne, gt, ge, lt, le, in, nin)

- `paypointId` (eq, ne, gt, ge, lt, le, in, nin)

- `organizationName` (eq, ne, ct, nct, in, nin)

- `paypointName` (eq, ne, ct, nct, in, nin)

- `entryName` (eq, ne, ct, nct, in, nin)

- `trackingNumber` (eq, ne, ct, nct, in, nin)

- `orderDate` (gt, ge, lt, le, eq, ne)

- `deliveredAt` (gt, ge, lt, le, eq, ne)

- `total` (eq, ne, gt, ge, lt, le, in, nin)

**Accepted comparison operators:**

- `eq` or empty => equal

- `gt` => greater than

- `ge` => greater or equal

- `lt` => less than

- `le` => less or equal

- `ne` => not equal

- `ct` => contains

- `nct` => not contains

- `in` => inside array

- `nin` => not inside array
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`. Defaults to `desc(orderDate)`, newest orders first.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListNotificationReports(Entry) -> *payabli.QueryResponseNotificationReports</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of all reports generated in the last 60 days for a single entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListNotificationReportsRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListNotificationReports(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `reportName` (ct, nct, eq, ne)
- `createdAt` (gt, ge, lt, le, eq, ne)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: reportName(ct)=tr  return all records containing the string "tr"
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListNotificationReportsOrg(OrgId) -> *payabli.QueryResponseNotificationReports</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of all reports generated in the last 60 days for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListNotificationReportsOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListNotificationReportsOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query <Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `reportName` (ct, nct, eq, ne)
- `createdAt` (gt, ge, lt, le, eq, ne)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: reportName(ct)=tr  return all records containing the string "tr"
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListNotifications(Entry) -> *payabli.QueryResponseNotifications</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of notifications for an entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListNotificationsRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListNotifications(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `frequency` (in, nin,ne, eq)
- `method` (in, nin, eq, ne)
- `event` (in, nin, eq, ne)
- `target` (ct, nct, eq, ne)
- `status` (eq, ne)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: totalAmount(gt)=20  return all records with totalAmount greater than 20.00
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListNotificationsOrg(OrgId) -> *payabli.QueryResponseNotifications</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return a list of notifications for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListNotificationsOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListNotificationsOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `frequency` (in, nin,ne, eq)
- `method` (in, nin, eq, ne)
- `event` (in, nin, eq, ne)
- `target` (ct, nct, eq, ne)
- `status` (eq, ne)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: totalAmount(gt)=20  return all records with totalAmount greater than 20.00
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListOrganizations(OrgId) -> *payabli.ListOrganizationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a list of an organization's suborganizations and their full details such as orgId, users, and settings. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListOrganizationsRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListOrganizations(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
**Accepted field names:**

- `createdAt` (gt, ge, lt, le, eq, ne)
- `startDate` (gt, ge, lt, le, eq, ne)
- `dbaname`  (ct, nct)
- `legalname`  (ct, nct)
- `ein`  (ct, nct)
- `address`  (ct, nct)
- `city`  (ct, nct)
- `state`  (ct, nct)
- `phone`  (ct, nct)
- `mcc`  (ct, nct)
- `owntype`  (ct, nct)
- `ownerName`  (ct, nct)
- `contactName`  (ct, nct)
- `orgParentname`  (ct, nct)
- `boardingId` (eq, ne)
- `entryName`  (ct, nct)

**Accepted comparison operators - enclosed between parentheses:**

- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array
- `nin` => not inside array

**Accepted parameters:**

- `limitRecord` : max number of records for query (default="20", "0" or negative value for all)
- `fromRecord` : initial record in query

Example: `dbaname(ct)=hoa` returns all records with a `dbaname` containing "hoa"
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListPayout(Entry) -> *payabli.QueryPayoutTransaction</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a list of money out transactions (payouts) for a paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListPayoutRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListPayout(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

Accepted field names:

  - `status` (in, nin, eq, ne)
  - `transactionDate` (gt, ge, lt, le, eq, ne)
  - `billNumber` (ct, nct)
  - `vendorNumber` (ct, nct, eq, ne)
  - `vendorName` (ct, nct, eq, ne)
  - `paymentMethod` (ct, nct, eq, ne, in, nin)
  - `paymentId` (ct, nct, eq, ne)
  - `orderId` (ne, eq)
  - `parentOrgId` (ne, eq, nin, in)
  - `batchNumber` (ct, nct, eq, ne)
  - `totalAmount` (gt, ge, lt, le, eq, ne)
  - `paypointLegal` (ne, eq, ct, nct)
  - `paypointDba` (ne, eq, ct, nct)
  - `accountId` (ne, eq, ct, nct)
  - `orgName` (ne, eq, ct, nct)
  - `externalPaypointID` (ct, nct, eq, ne)
  - `paypointId` (eq, ne)
  - `vendorId` (eq, ne)
  - `vendorEIN` (ct, nct, eq, ne)
  - `vendorPhone` (ct, nct, eq, ne)
  - `vendorEmail` (ct, nct, eq, ne)
  - `vendorAddress` (ct, nct, eq, ne)
  - `vendorCity` (ct, nct, eq, ne)
  - `vendorState` (ct, nct, eq, ne)
  - `vendorCountry` (ct, nct, eq, ne)
  - `vendorZip` (ct, nct, eq, ne)
  - `vendorMCC` (ct, nct, eq, ne)
  - `vendorLocationCode` (ct, nct, eq, ne)
  - `vendorCustomField1` (ct, nct, eq, ne)
  - `vendorCustomField2` (ct, nct, eq, ne)
  - `comments` (ct, nct)
  - `payaccountCurrency` (ne, eq, in, nin)
  - `remitAddress` (ct, nct)
  - `source` (ct, nct, eq, ne)
  - `updatedOn` (gt, ge, lt, le, eq, ne)
  - `feeAmount` (gt, ge, lt, le, eq, ne)
  - `lotNumber` (ct, nct)
  - `customerVendorAccount` (ct, nct, eq, ne)
  - `batchId` (eq, ne)
  - `AchTraceNumber` (eq, ne)
  - `payoutProgram`(eq, ne) the options are `managed` or `odp`. For example, `payoutProgram(eq)=managed` returns all records with a `payoutProgram` equal to `managed`.

  Accepted comparison operators - enclosed between parentheses:
  - eq or empty => equal
  - gt => greater than
  - ge => greater or equal
  - lt => less than
  - le => less or equal
  - ne => not equal
  - ct => contains
  - nct => not contains
  - in => inside array separated by \"|\"
  - nin => not inside array separated by \"|\"

  Accepted parameters:

  - limitRecord : max number of records for query (default=\"20\", \"0\" or negative value for all)
  - fromRecord : initial record in query
  - sortBy : indicate field name and direction to sort the results

  Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00

  Example: `sortBy=desc(netamount)` returns all records sorted by `netAmount` descending
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListPayoutOrg(OrgId) -> *payabli.QueryPayoutTransaction</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a list of money out transactions (payouts) for an organization. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListPayoutOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListPayoutOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
Accepted field names:

  - `status` (in, nin, eq, ne)
  - `transactionDate` (gt, ge, lt, le, eq, ne)
  - `billNumber` (ct, nct)
  - `vendorNumber` (ct, nct, eq, ne)
  - `vendorName` (ct, nct, eq, ne)
  - `parentOrgId` (ne, eq, nin, in)
  - `paymentMethod` (ct, nct, eq, ne, in, nin)
  - `paymentId` (ct, nct, eq, ne)
  - `orderId` (ne, eq)
  - `batchNumber` (ct, nct, eq, ne)
  - `totalAmount` (gt, ge, lt, le, eq, ne)
  - `paypointLegal` (ne, eq, ct, nct)
  - `paypointDba` (ne, eq, ct, nct)
  - `accountId` (ne, eq, ct, nct)
  - `orgName` (ne, eq, ct, nct)
  - `externalPaypointID` (ct, nct, eq, ne)
  - `paypointId` (eq, ne)
  - `vendorId` (eq, ne)
  - `vendorEIN` (ct, nct, eq, ne)
  - `vendorPhone` (ct, nct, eq, ne)
  - `vendorEmail` (ct, nct, eq, ne)
  - `vendorAddress` (ct, nct, eq, ne)
  - `vendorCity` (ct, nct, eq, ne)
  - `vendorState` (ct, nct, eq, ne)
  - `vendorCountry` (ct, nct, eq, ne)
  - `vendorZip` (ct, nct, eq, ne)
  - `vendorMCC` (ct, nct, eq, ne)
  - `vendorLocationCode` (ct, nct, eq, ne)
  - `vendorCustomField1` (ct, nct, eq, ne)
  - `vendorCustomField2` (ct, nct, eq, ne)
  - `comments` (ct, nct)
  - `payaccountCurrency` (ne, eq, in, nin)
  - `remitAddress` (ct, nct)
  - `source` (ct, nct, eq, ne)
  - `updatedOn` (gt, ge, lt, le, eq, ne)
  - `feeAmount` (gt, ge, lt, le, eq, ne)
  - `lotNumber` (ct, nct)
  - `customerVendorAccount` (ct, nct, eq, ne)
  - `batchId` (eq, ne)
  - `AchTraceNumber` (eq, ne)
  - `payoutProgram`(eq, ne) the options are `managed` or `odp`. For example, `payoutProgram(eq)=managed` returns all records with a `payoutProgram` equal to `managed`.

  Accepted comparison operators - enclosed between parentheses:
  - eq or empty => equal
  - gt => greater than
  - ge => greater or equal
  - lt => less than
  - le => less or equal
  - ne => not equal
  - ct => contains
  - nct => not contains
  - in => inside array separated by \"|\"
  - nin => not inside array separated by \"|\"

  Accepted parameters:

  - limitRecord : max number of records for query (default=\"20\", \"0\" or negative value for all)
  - fromRecord : initial record in query
  - sortBy : indicate field name and direction to sort the results

  Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00

  Example: `sortBy=desc(netamount)` returns all records sorted by `netAmount` descending
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListPaypoints(OrgId) -> *payabli.QueryEntrypointResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of paypoints in an organization. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListPaypointsRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListPaypoints(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
**Accepted field names:**

- `createdAt` (gt, ge, lt, le, eq, ne)
- `lastModified` (gt, ge, lt, le, eq, ne)
- `startDate` (gt, ge, lt, le, eq, ne)
- `dbaname`  (ct, nct)
- `status` (eq, ne)
- `legalname`  (ct, nct)
- `externalPaypointID` (ct, nct)
- `ein`  (ct, nct)
- `address`  (ct, nct)
- `city`  (ct, nct)
- `state`  (ct, nct)
- `phone`  (ct, nct)
- `mcc`  (ct, nct)
- `owntype`  (ct, nct)
- `ownerName`  (ct, nct)
- `contactName`  (ct, nct)
- `paypointId` (eq, ne)
- `orgParentname`  (ct, nct, in, nin)
- `boardingId` (eq, ne)
- `entryName`  (ct, nct)
- `externalOrgID` (ct, nct)

**Accepted comparison operators - enclosed between parentheses:**

- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array
- `nin` => not inside array

**Accepted parameters:**

- `limitRecord` : max number of records for query (default="20", "0" or negative value for all)
- `fromRecord` : initial record in query

Example: `dbaname(ct)=hoa` returns all records with a `dbaname` containing "hoa"
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListSettlements(Entry) -> *payabli.QueryResponseSettlements</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of settled transactions for a paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListSettlementsRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListSettlements(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.

**Accepted field names:**

- `settlementDate` (gt, ge, lt, le, eq, ne)
- `depositDate` (gt, ge, lt, le, eq, ne): the date the funds were deposited. A released payment matches the deposit date of the batch it's funded in, not its original batch. See [Held and released payments](/guides/pay-in-batches-funding-overview#held-and-released-payments).
- `transId`  (ne, eq, ct, nct)
- `gatewayTransId`  (ne, eq, ct, nct)
- `method`   (in, nin, eq, ne)
- `settledAmount`  (gt, ge, lt, le, eq, ne)
- `operation`    (in, nin, eq, ne)
- `source`   (in, nin, eq, ne)
- `batchNumber`  (ct, nct, eq, ne)
- `payaccountLastfour`   (nct, ct)
- `payaccountType`   (ne, eq, in, nin)
- `customerFirstname`   (ct, nct, eq, ne)
- `customerLastname`    (ct, nct, eq, ne)
- `customerName`   (ct, nct)
- `customerId`  (eq, ne)
- `customerNumber`  (ct, nct, eq, ne)
- `customerCompanyname`    (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity`    (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity`    (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId`  (eq) *mandatory when entry=org*
- `isHold` (eq, ne)
- `paypointId`  (ne, eq)
- `paypointLegal`  (ne, eq, ct, nct)
- `paypointDba`  (ne, eq, ct, nct)
- `orgName`  (ne, eq, ct, nct)
- `batchId` (ct, nct, eq, neq)
- `additional-xxx`  (ne, eq, ct, nct) where xxx is the additional field name

**Accepted comparison operators:**
- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array separated by "|"
- `nin` => not inside array separated by "|"

**Accepted parameters:**

- `limitRecord`: max number of records for query (default="20", "0" or negative value for all)
- `fromRecord`: initial record in query

Example: `settledAmount(gt)=20` returns all records with a `settledAmount` greater than 20.00.
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListSettlementsOrg(OrgId) -> *payabli.QueryResponseSettlements</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of settled transactions for an organization. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListSettlementsOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListSettlementsOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.

**Accepted field names:**

- `settlementDate` (gt, ge, lt, le, eq, ne)
- `depositDate` (gt, ge, lt, le, eq, ne): the date the funds were deposited. A released payment matches the deposit date of the batch it's funded in, not its original batch. See [Held and released payments](/guides/pay-in-batches-funding-overview#held-and-released-payments).
- `transId`  (ne, eq, ct, nct)
- `gatewayTransId`  (ne, eq, ct, nct)
- `method`   (in, nin, eq, ne)
- `settledAmount`  (gt, ge, lt, le, eq, ne)
- `operation`    (in, nin, eq, ne)
- `source`   (in, nin, eq, ne)
- `batchNumber`  (ct, nct, eq, ne)
- `payaccountLastfour`   (nct, ct)
- `payaccountType`   (ne, eq, in, nin)
- `customerFirstname`   (ct, nct, eq, ne)
- `customerLastname`    (ct, nct, eq, ne)
- `customerName`   (ct, nct)
- `customerId`  (eq, ne)
- `customerNumber`  (ct, nct, eq, ne)
- `customerCompanyname`    (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity`    (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity`    (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId`  (eq) *mandatory when entry=org*
- `isHold` (eq, ne)
- `paypointId`  (ne, eq)
- `paypointLegal`  (ne, eq, ct, nct)
- `paypointDba`  (ne, eq, ct, nct)
- `orgName`  (ne, eq, ct, nct)
- `batchId` (ct, nct, eq, neq)
- `additional-xxx`  (ne, eq, ct, nct) where xxx is the additional field name

**Accepted comparison operators:**
- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array separated by "|"
- `nin` => not inside array separated by "|"

**Accepted parameters:**

- `limitRecord`: max number of records for query (default="20", "0" or negative value for all)
- `fromRecord`: initial record in query

Example: `settledAmount(gt)=20` returns all records with a `settledAmount` greater than 20.00.
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListSubscriptions(Entry) -> *payabli.QuerySubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of subscriptions for a single paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListSubscriptionsRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListSubscriptions(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.

**Accepted field names:**

- `startDate` (gt, ge, lt, le, eq, ne)
- `endDate` (gt, ge, lt, le, eq, ne)
- `nextDate` (gt, ge, lt, le, eq, ne)
- `frequency` (in, nin, ne, eq)
- `method` (in, nin, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `netAmount` (gt, ge, lt, le, eq, ne)
- `feeAmount` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `untilcancelled` (eq, ne)
- `subscriptionType` (eq, ne, in, nin). Filters by subscription type. Accepts `Regular` or `BalanceDriven`. Case-insensitive. Example: `subscriptionType(in)=Regular|BalanceDriven`.
- `payaccountLastfour` (nct, ct)
- `payaccountType` (ne, eq, in, nin)
- `payaccountCurrency` (ne, eq, in, nin)
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId` (eq)
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `externalPaypointId` (ct, nct, ne, eq)
- `subId` (eq, ne)
- `idPmethod` (eq, ne, ct, nct, in, nin). Filters by the subscription's linked stored method identifier (the value returned in `StoredMethod.IdPmethod`). Case-insensitive. Subscriptions without a linked stored method are excluded from matches. Example: `idPmethod(eq,6edcbb56-9c0e-4003-b3d1-99abf149ba0e)`.
- `orderDescription` (ct, nct)
- `cycles` (eq, ne, gt, ge, lt, le)
- `leftcycles` (eq, ne, gt, ge, lt, le)
- `createdAt` (eq, ne, gt, ge, lt, le)
- `updatedOn` (eq, ne, gt, ge, lt, le)
- `invoiceNumber` (ct, nct)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name

**Accepted comparison operators:**
- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array
- `nin` => not inside array
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListSubscriptionsOrg(OrgId) -> *payabli.QuerySubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of subscriptions for a single org. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListSubscriptionsOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListSubscriptionsOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.

**Accepted field names:**

- `startDate` (gt, ge, lt, le, eq, ne)
- `endDate` (gt, ge, lt, le, eq, ne)
- `nextDate` (gt, ge, lt, le, eq, ne)
- `frequency` (in, nin, ne, eq)
- `method` (in, nin, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `netAmount` (gt, ge, lt, le, eq, ne)
- `feeAmount` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `untilcancelled` (eq, ne)
- `subscriptionType` (eq, ne, in, nin). Filters by subscription type. Accepts `Regular` or `BalanceDriven`. Case-insensitive. Example: `subscriptionType(in)=Regular|BalanceDriven`.
- `payaccountLastfour` (nct, ct)
- `payaccountType` (ne, eq, in, nin)
- `payaccountCurrency` (ne, eq, in, nin)
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId` (eq)
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `externalPaypointId` (ct, nct, ne, eq)
- `subId` (eq, ne)
- `idPmethod` (eq, ne, ct, nct, in, nin). Filters by the subscription's linked stored method identifier (the value returned in `StoredMethod.IdPmethod`). Case-insensitive. Subscriptions without a linked stored method are excluded from matches. Example: `idPmethod(eq,6edcbb56-9c0e-4003-b3d1-99abf149ba0e)`.
- `orderDescription` (ct, nct)
- `cycles` (eq, ne, gt, ge, lt, le)
- `leftcycles` (eq, ne, gt, ge, lt, le)
- `createdAt` (eq, ne, gt, ge, lt, le)
- `updatedOn` (eq, ne, gt, ge, lt, le)
- `invoiceNumber` (ct, nct)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name

**Accepted comparison operators:**
- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array
- `nin` => not inside array
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListPayoutSubscriptions(Entry) -> *payabli.QueryPayoutSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of payout subscriptions for a single paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response. See [Manage payout subscriptions](/guides/pay-out-developer-payout-subscriptions-manage) for more information.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListPayoutSubscriptionsRequest{
    FromRecord: payabli.Int(
        0,
    ),
    LimitRecord: payabli.Int(
        20,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListPayoutSubscriptions(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/payoutsubscriptions/entry123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/payoutsubscriptions/entry123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.
**Accepted field names:**

- `startDate` (gt, ge, lt, le, eq, ne)
- `endDate` (gt, ge, lt, le, eq, ne)
- `nextDate` (gt, ge, lt, le, eq, ne)
- `frequency` (in, nin, ne, eq)
- `method` (in, nin, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `netAmount` (gt, ge, lt, le, eq, ne)
- `feeAmount` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `untilcancelled` (eq, ne)
- `payaccountLastfour` (ct, nct)
- `payaccountType` (ne, eq, in, nin)
- `payaccountCurrency` (ne, eq, in, nin)
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct, nin, in)
- `parentOrgId` (ne, eq, nin, in)
- `subscriptionId` (eq, ne)
- `billId` (eq, ne)
- `orderDescription` (ct, nct)
- `cycles` (eq, ne, gt, ge, lt, le)
- `leftcycles` (eq, ne, gt, ge, lt, le)
- `createdAt` (eq, ne, gt, ge, lt, le)
- `updatedOn` (eq, ne, gt, ge, lt, le)
- `vendorNumber` (ne, eq, ct, nct)
- `name` (ne, eq, ct, nct)
- `phone` (ne, eq, ct, nct)
- `email` (ne, eq, ct, nct)
- `address` (ne, eq, ct, nct)
- `remitAddress` (ct, nct)
- `city` (ne, eq, ct, nct)
- `state` (ne, eq, ct, nct)
- `country` (ne, eq, ct, nct)
- `zip` (ne, eq, ct, nct)

**Accepted comparison operators:**
- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array
- `nin` => not inside array
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListPayoutSubscriptionsOrg(OrgId) -> *payabli.QueryPayoutSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of payout subscriptions for a single org. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response. See [Manage payout subscriptions](/guides/pay-out-developer-payout-subscriptions-manage) for more information.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListPayoutSubscriptionsOrgRequest{
    FromRecord: payabli.Int(
        0,
    ),
    LimitRecord: payabli.Int(
        20,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListPayoutSubscriptionsOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/payoutsubscriptions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/payoutsubscriptions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.
**Accepted field names:**

- `startDate` (gt, ge, lt, le, eq, ne)
- `endDate` (gt, ge, lt, le, eq, ne)
- `nextDate` (gt, ge, lt, le, eq, ne)
- `frequency` (in, nin, ne, eq)
- `method` (in, nin, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `netAmount` (gt, ge, lt, le, eq, ne)
- `feeAmount` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `untilcancelled` (eq, ne)
- `payaccountLastfour` (ct, nct)
- `payaccountType` (ne, eq, in, nin)
- `payaccountCurrency` (ne, eq, in, nin)
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct, nin, in)
- `parentOrgId` (ne, eq, nin, in)
- `subscriptionId` (eq, ne)
- `billId` (eq, ne)
- `orderDescription` (ct, nct)
- `cycles` (eq, ne, gt, ge, lt, le)
- `leftcycles` (eq, ne, gt, ge, lt, le)
- `createdAt` (eq, ne, gt, ge, lt, le)
- `updatedOn` (eq, ne, gt, ge, lt, le)
- `vendorNumber` (ne, eq, ct, nct)
- `name` (ne, eq, ct, nct)
- `phone` (ne, eq, ct, nct)
- `email` (ne, eq, ct, nct)
- `address` (ne, eq, ct, nct)
- `remitAddress` (ct, nct)
- `city` (ne, eq, ct, nct)
- `state` (ne, eq, ct, nct)
- `country` (ne, eq, ct, nct)
- `zip` (ne, eq, ct, nct)

**Accepted comparison operators:**
- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array
- `nin` => not inside array
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListTransactions(Entry) -> *payabli.QueryResponseTransactions</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of transactions for a paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.

By default, this endpoint returns only transactions from the last 60 days. To query transactions outside of this period, include `transactionDate` filters.

These request parameters filter for transactions between April 1, 2024 and April 9, 2024.

```bash
curl -X GET https://api-sandbox.payabli.com/api/Query/transactions/8cfec329267?limitRecord=20&fromRecord=0&transactionDate(ge)=2024-04-01T00:00:00&transactionDate(le)=2024-04-09T23:59:59 \
  -H 'requestToken: <API TOKEN>'
```
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListTransactionsRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListTransactions(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.

**Accepted field names:**

- `transactionDate` (gt, ge, lt, le, eq, ne)
- `transId` (ne, eq, ct, nct, in, nin)
- `gatewayTransId` (ne, eq, ct, nct)
- `orderId` (ne, eq)
- `scheduleId` (ne, eq)
- `returnId` (ne, eq)
- `refundId` (ne, eq)
- `rejectId` (ne, eq)
- `idTrans` (ne, eq)
- `orgId` (ne, eq)
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `externalPaypointId` (ct, nct, eq, ne)
- `method` (in, nin, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `netAmount` (gt, ge, lt, le, eq, ne)
- `feeAmount` (gt, ge, lt, le, eq, ne)
- `operation` (in, nin, eq, ne)
- `source` (in, nin, eq, ne, ct, nct)
- `status` (in, nin, eq, ne)
- `settlementStatus` (in, nin, eq, ne)
- `batchNumber` (nct, ct)
- `invoiceNumber` (ct, nct)
- `ipAddress` (eq, ne)
- `authCode` (ct, nct)
- `orderDescription` (ct, nct)
- `payaccountLastfour` (nct, ct)
- `payaccountType` (ne, eq, in, nin)
- `payaccountCurrency` (ne, eq, in, nin)
- `binCardType` (eq, ne, in, nin). Filters by card type for card transactions. Accepts `CREDIT`, `DEBIT`, or `PREPAID`. Case-insensitive.
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `deviceId` (ct, nct, in, nin, eq, ne)
- `DeviceEntryMode` (eq, ne, in, nin). Filters by how the device read the card: `Chip`, `Contactless`, `Swipe`, `Manual`, `Fallback`, or `None`. Case-insensitive. Separate multiple values with `|`, for example `DeviceEntryMode(in)=Chip|Contactless`. `ne` and `nin` also return transactions with no entry mode, such as non-device transactions. An unrecognized value is ignored, so the filter isn't applied.
- `AchSecCode` ( ct, nct, in, nin, eq, ne)
- `AchHolderType` (ct, nct, in, nin, eq, and ne)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name related to customer data
- 'invoiceAdditional-xxx' (ne, eq, ct, nct) where xxx is the additional field name related to invoice data

**Accepted comparison operators:**
- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array
- `nin` => not inside array
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListTransactionsOrg(OrgId) -> *payabli.QueryResponseTransactions</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of transactions for an organization. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.

By default, this endpoint returns only transactions from the last 60 days. To query transactions outside of this period, include `transactionDate` filters.

These request parameters filter for transactions between April 1, 2024 and April 9, 2024.

```bash
curl -X GET "https://api-sandbox.payabli.com/api/Query/transactions/org/1?limitRecord=20&fromRecord=0&transactionDate(ge)=2024-04-01T00:00:00&transactionDate(le)=2024-04-09T23:59:59" \
  -H 'requestToken: <API TOKEN>'
```
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListTransactionsOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListTransactionsOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.

**Accepted field names:**

- `transactionDate` (gt, ge, lt, le, eq, ne)
- `transId` (ne, eq, ct, nct, in, nin)
- `gatewayTransId` (ne, eq, ct, nct)
- `orderId` (ne, eq)
- `scheduleId` (ne, eq)
- `returnId` (ne, eq)
- `refundId` (ne, eq)
- `rejectId` (ne, eq)
- `idTrans` (ne, eq)
- `orgId` (ne, eq)
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `externalPaypointId` (ct, nct, eq, ne)
- `method` (in, nin, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `netAmount` (gt, ge, lt, le, eq, ne)
- `feeAmount` (gt, ge, lt, le, eq, ne)
- `operation` (in, nin, eq, ne)
- `source` (in, nin, eq, ne, ct, nct)
- `status` (in, nin, eq, ne)
- `settlementStatus` (in, nin, eq, ne)
- `batchNumber` (nct, ct)
- `invoiceNumber` (ct, nct)
- `authCode` (ct, nct)
- `orderDescription` (ct, nct)
- `payaccountLastfour` (nct, ct)
- `payaccountType` (ne, eq, in, nin)
- `payaccountCurrency` (ne, eq, in, nin)
- `binCardType` (eq, ne, in, nin). Filters by card type for card transactions. Accepts `CREDIT`, `DEBIT`, or `PREPAID`. Case-insensitive.
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `deviceId` (ct, nct, in, nin, eq, ne)
- `DeviceEntryMode` (eq, ne, in, nin). Filters by how the device read the card: `Chip`, `Contactless`, `Swipe`, `Manual`, `Fallback`, or `None`. Case-insensitive. Separate multiple values with `|`, for example `DeviceEntryMode(in)=Chip|Contactless`. `ne` and `nin` also return transactions with no entry mode, such as non-device transactions. An unrecognized value is ignored, so the filter isn't applied.
- `AchSecCode` ( ct, nct, in, nin, eq, ne)
- `AchHolderType`` (ct, nct, in, nin, eq, and ne)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name related to customer data
- 'invoiceAdditional-xxx' (ne, eq, ct, nct) where xxx is the additional field name related to invoice data

**Accepted comparison operators:**
- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array
- `nin` => not inside array
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListTransferDetails(Entry, TransferId) -> *payabli.QueryTransferDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of transfer details records for a paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListTransfersPaypointRequest{}
client.Query.ListTransferDetails(
    context.TODO(),
    "8cfec329267",
    4521,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**transferId:** `int` — The numeric identifier for the transfer, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*payabli.LimitRecord` — Max number of records to return for the query. Use `0` or negative value to return all records. Defaults to 20.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter
the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions
Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference)
for more information.


**Accepted field names:**

  - `grossAmount` (gt, ge, lt, le, eq, ne)
  - `chargeBackAmount` (gt, ge, lt, le, eq, ne)
  - `returnedAmount` (gt, ge, lt, le, eq, ne)
  - `billingFeeAmount` (gt, ge, lt, le, eq, ne)
  - `thirdPartyPaidAmount` (gt, ge, lt, le, eq, ne)
  - `netFundedAmount` (gt, ge, lt, le, eq, ne)
  - `adjustmentAmount` (gt, ge, lt, le, eq, ne)
  - `splitFundingAmount` (gt, ge, lt, le, eq, ne)
  - `operation` (in, nin, eq, ne)
  - `transactionId` (eq, ne, in, nin)
  - `category` (eq, ne, ct, nct)
  - `type` (eq, ne, in, nin)
  - `method` (eq, ne, in, nin)
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListTransfers(Entry) -> *payabli.TransferQueryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of transfers for a paypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListTransfersRequest{
    FromRecord: payabli.Int(
        0,
    ),
    LimitRecord: payabli.Int(
        20,
    ),
}
client.Query.ListTransfers(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query. See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client.

  For example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
Accepted field names:

  - `transferDate` (gt, ge, lt, le, eq, ne)
  - `grossAmount` (gt, ge, lt, le, eq, ne)
  - `chargeBackAmount` (gt, ge, lt, le, eq, ne)
  - `returnedAmount` (gt, ge, lt, le, eq, ne)
  - `billingFeeAmount` (gt, ge, lt, le, eq, ne)
  - `thirdPartyPaidAmount` (gt, ge, lt, le, eq, ne)
  - `netFundedAmount` (gt, ge, lt, le, eq, ne)
  - `adjustmentAmount` (gt, ge, lt, le, eq, ne)
  - `processor` (ne, eq, ct, nct)
  - `transferStatus` (ne, eq, in, nin)
  - `batchNumber` (ne, eq, ct, nct)
  - `batchId` (ne, eq, in, nin)
  - `transferId` (in, nin, eq, ne)
  - `bankAccountNumber` (ct, nct, ne, eq)
  - `bankRoutingNumber` (ct, nct, ne, eq)
  - `batchCurrency` (in, nin, ne, eq)
  - `parentOrgName` (ct, nct, ne, eq)
  - `parentOrgId` (ct, nct, ne, eq)
  - `externalPaypointID` (ct, nct)
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListTransfersOrg(OrgId) -> *payabli.TransferQueryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of transfers for an org. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListTransfersRequestOrg{
    FromRecord: payabli.Int(
        0,
    ),
    LimitRecord: payabli.Int(
        20,
    ),
}
client.Query.ListTransfersOrg(
    context.TODO(),
    int64(900123),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `payabli.Orgid` — Organization ID. Unique identifier assigned to an org by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query. See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client.

  For example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
Accepted field names:

  - `transferDate` (gt, ge, lt, le, eq, ne)
  - `grossAmount` (gt, ge, lt, le, eq, ne)
  - `chargeBackAmount` (gt, ge, lt, le, eq, ne)
  - `returnedAmount` (gt, ge, lt, le, eq, ne)
  - `billingFeeAmount` (gt, ge, lt, le, eq, ne)
  - `thirdPartyPaidAmount` (gt, ge, lt, le, eq, ne)
  - `netFundedAmount` (gt, ge, lt, le, eq, ne)
  - `adjustmentAmount` (gt, ge, lt, le, eq, ne)
  - `processor` (ne, eq, ct, nct)
  - `transferStatus` (ne, eq, in, nin)
  - `batchNumber` (ne, eq, ct, nct)
  - `batchId` (ne, eq, in, nin)
  - `transferId` (in, nin, eq, ne)
  - `bankAccountNumber` (ct, nct, ne, eq)
  - `bankRoutingNumber` (ct, nct, ne, eq)
  - `batchCurrency` (in, nin, ne, eq)
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListTransfersOutOrg(OrgId) -> *payabli.TransferOutQueryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of outbound transfers for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListTransfersOutOrgRequest{
    FromRecord: payabli.Int(
        0,
    ),
    LimitRecord: payabli.Int(
        20,
    ),
}
client.Query.ListTransfersOutOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query. See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client.

  For example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
Accepted field names:

  - `transferDate` (gt, ge, lt, le, eq, ne)
  - `grossAmount` (gt, ge, lt, le, eq, ne)
  - `returnedAmount` (gt, ge, lt, le, eq, ne)
  - `billingFeeAmount` (gt, ge, lt, le, eq, ne)
  - `netFundedAmount` (gt, ge, lt, le, eq, ne)
  - `processor` (ne, eq, ct, nct)
  - `transferStatus` (ne, eq, in, nin)
  - `transferId` (ne, eq, in, nin)
  - `paypointLegalName` (ne, eq, ct, nct)
  - `paypointDbaName` (ne, eq, ct, nct)
  - `batchNumber` (ne, eq, ct, nct)
  - `batchId` (ne, eq, in, nin)
  - `detailType` (eq, ne, in, nin, ct, nct)
  - `detailMethod` (eq, ne, in, nin, ct, nct)
  - `paymentId` (ne, eq, in, nin): The payout's payment ID. Returns every transfer linked to that payout: the payout transfer, any refund and stale check refund transfers, and the billing fee transfer.
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListTransfersOutPaypoint(Entry) -> *payabli.TransferOutQueryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of outbound transfers for a paypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListTransfersOutPaypointRequest{
    FromRecord: payabli.Int(
        0,
    ),
    LimitRecord: payabli.Int(
        20,
    ),
}
client.Query.ListTransfersOutPaypoint(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query. See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client.

  For example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
Accepted field names:

  - `transferDate` (gt, ge, lt, le, eq, ne)
  - `grossAmount` (gt, ge, lt, le, eq, ne)
  - `returnedAmount` (gt, ge, lt, le, eq, ne)
  - `billingFeeAmount` (gt, ge, lt, le, eq, ne)
  - `netFundedAmount` (gt, ge, lt, le, eq, ne)
  - `processor` (ne, eq, ct, nct)
  - `transferStatus` (ne, eq, in, nin)
  - `transferId` (ne, eq, in, nin)
  - `paypointLegalName` (ne, eq, ct, nct)
  - `paypointDbaName` (ne, eq, ct, nct)
  - `batchNumber` (ne, eq, ct, nct)
  - `batchId` (ne, eq, in, nin)
  - `detailType` (eq, ne, in, nin, ct, nct)
  - `detailMethod` (eq, ne, in, nin, ct, nct)
  - `paymentId` (ne, eq, in, nin): The payout's payment ID. Returns every transfer linked to that payout: the payout transfer, any refund and stale check refund transfers, and the billing fee transfer.
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListTransferDetailsOut(Entry, TransferId) -> *payabli.TransferOutDetailQueryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details for a specific outbound transfer. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListTransferDetailsOutRequest{
    FromRecord: payabli.Int(
        0,
    ),
    LimitRecord: payabli.Int(
        20,
    ),
}
client.Query.ListTransferDetailsOut(
    context.TODO(),
    "8cfec329267",
    4521,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**transferId:** `int` — The numeric identifier for the transfer, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query. See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for more information.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client.

  For example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
Accepted field names:

  - `grossAmount` (gt, ge, lt, le, eq, ne)
  - `returnedAmount` (gt, ge, lt, le, eq, ne)
  - `billingFeeAmount` (gt, ge, lt, le, eq, ne)
  - `netFundedAmount` (gt, ge, lt, le, eq, ne)
  - `adjustmentAmount` (gt, ge, lt, le, eq, ne)
  - `transactionId` (eq, ne, in, nin)
  - `category` (eq, ne, ct, nct)
  - `type` (eq, ne, in, nin)
  - `method` (eq, ne, in, nin)
  - `walletType` (eq, ne, in, nin)
  - `splitFundingAmount` (gt, ge, lt, le, eq, ne)
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListUsersOrg(OrgId) -> *payabli.QueryUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get list of users for an org. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListUsersOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListUsersOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**

- `createdDate` (gt, ge, lt, le, eq, ne)
- `name`  (ne, eq, ct, nct)
- `email`  (ne, eq, ct, nct)
- `status`   (in, nin, eq, ne)
- `role.xxx`  (ne, eq, ct, nct) where xxx is the role field: `roleLabel` or `roleValue`

**Accepted comparison operators - enclosed between parentheses:**

- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array separated by "|"
- `nin` => not inside array separated by "|"

**Accepted parameters:**
- `limitRecord`: max number of records for query (default="20", "0" or negative value for all)
- `fromRecord`: initial record in query

Example: `name(ct)=john`  return all records with name containing 'john'.
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListUsersPaypoint(Entry) -> *payabli.QueryUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get list of users for a paypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListUsersPaypointRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListUsersPaypoint(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**

- `createdDate` (gt, ge, lt, le, eq, ne)
- `name`  (ne, eq, ct, nct)
- `email`  (ne, eq, ct, nct)
- `status`   (in, nin, eq, ne)
- `role.xxx`  (ne, eq, ct, nct) where xxx is the role field: `roleLabel` or `roleValue`

**Accepted comparison operators - enclosed between parentheses:**

- `eq` or empty => equal
- `gt` => greater than
- `ge` => greater or equal
- `lt` => less than
- `le` => less or equal
- `ne` => not equal
- `ct` => contains
- `nct` => not contains
- `in` => inside array separated by "|"
- `nin` => not inside array separated by "|"

**Accepted parameters:**
- `limitRecord`: max number of records for query (default="20", "0" or negative value for all)
- `fromRecord`: initial record in query

Example: `name(ct)=john`  return all records with name containing 'john'
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListVendors(Entry) -> *payabli.QueryResponseVendors</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of vendors for an entrypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListVendorsRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListVendors(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `method` (in, nin, eq, ne)
- `enrollmentStatus` (in,nin, eq, ne)
- `status` (in, nin, eq, ne)
- `vendorNumber` (ct, nct, eq, ne)
- `name` (ct, nct, eq, ne)
- `ein` (ct, nct, eq, ne)
- `phone` (ct, nct, eq, ne)
- `email` (ct, nct, eq, ne)
- `remitEmail` (ct, nct, eq, ne)
- `address` (ct, nct, eq, ne)
- `city` (ct, nct, eq, ne)
- `state` (ct, nct, eq, ne)
- `country` (ct, nct, eq, ne)
- `zip` (ct, nct, eq, ne)
- `mcc` (ct, nct, eq, ne)
- `locationCode` (ct, nct, eq, ne)
- `paypointLegal` (ne, eq, ct, nct)
- `parentOrgId` (ne, eq, nin, in)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListVendorsOrg(OrgId) -> *payabli.QueryResponseVendors</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of vendors for an organization. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListVendorsOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListVendorsOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `method` (in, nin, eq, ne)
- `enrollmentStatus` (in,nin, eq, ne)
- `status` (in, nin, eq, ne)
- `vendorNumber` (ct, nct, eq, ne)
- `name` (ct, nct, eq, ne)
- `ein` (ct, nct, eq, ne)
- `phone` (ct, nct, eq, ne)
- `email` (ct, nct, eq, ne)
- `remitEmail` (ct, nct, eq, ne)
- `address` (ct, nct, eq, ne)
- `city` (ct, nct, eq, ne)
- `state` (ct, nct, eq, ne)
- `country` (ct, nct, eq, ne)
- `zip` (ct, nct, eq, ne)
- `mcc` (ct, nct, eq, ne)
- `locationCode` (ct, nct, eq, ne)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `parentOrgId` (ne, eq, nin, in)
- `orgName` (ne, eq, ct, nct)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListVcards(Entry) -> *payabli.VCardQueryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of vcards (virtual credit cards) issued for an entrypoint. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListVcardsRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListVcards(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
Accepted field names:

  - `status` (eq, ne, ct, nct, sw, ew)
  - `createdAt` (gt, ge, lt, le, eq, ne)
  - `cardToken` (ct, nct, eq, ne)
  - `lastFour` (ct, nct, eq, ne)
  - `expirationDate` (ct, nct, eq, ne)
  - `payoutId` (eq, ne, gt, ge, lt, le)
  - `vendorId` (eq, ne, gt, ge, lt, le)
  - `miscData1` (ct, nct, eq, ne)
  - `miscData2` (ct, nct, eq, ne)
  - `currentUses` (gt, ge, lt, le, eq, ne)
  - `amount` (gt, ge, lt, le, eq, ne)
  - `balance` (gt, ge, lt, le, eq, ne)
  - `paypointLegal` (ne, eq, ct, nct)
  - `paypointDba` (ne, eq, ct, nct)
  - `orgName` (eq, ne, ct, nct, sw, ew)
  - `externalPaypointId` (ct, nct, eq, ne)
  - `paypointId` (eq, ne, gt, ge, lt, le)
  - `cardType` (eq, ne, gt, ge, lt, le)

Accepted comparison operators - enclosed between parentheses:

  - eq or empty => equal
  - gt => greater than
  - ge => greater or equal
  - lt => less than
  - le => less or equal
  - ne => not equal
  - ct => contains
  - nct => not contains
  - sw => starts with
  - ew => ends with
  - in => inside array separated by "|"
  - nin => not inside array separated by "|"
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListVcardsTransactions(Entry) -> *payabli.VCardTransactionQueryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of virtual card transactions for an entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListVcardsTransactionsRequest{
    FromRecord: payabli.Int(
        0,
    ),
    LimitRecord: payabli.Int(
        20,
    ),
    SortBy: payabli.String(
        "desc(CreatedOn)",
    ),
}
client.Query.ListVcardsTransactions(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/vcardsTransactions/8cfec329267?parameters=transactionAmount(gt)=100&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/vcardsTransactions/8cfec329267?transactionAmount(gt)=100&limitRecord=20
</Info>

Accepted field names:

  - `identifier` (eq, ne, ct, nct)
  - `transactionType` (eq, ne, ct, nct)
  - `transactionStatus` (eq, ne, ct, nct, in, nin)
  - `transactionAmount` (eq, ne, gt, ge, lt, le, ct, nct)
  - `transactionCreatedOn` (eq, ne, gt, ge, lt, le)
  - `cardToken` (ct, nct, eq, ne)
  - `lastFour` (ct, nct, eq, ne)
  - `expirationDate` (ct, nct, eq, ne)
  - `mcc` (ct, nct, eq, ne)
  - `payoutId` (gt, lt, eq, ne)
  - `customerId` (gt, lt, eq, ne)
  - `vendorId` (gt, lt, eq, ne)
  - `miscData1` (ct, nct, eq, ne)
  - `miscData2` (ct, nct, eq, ne)
  - `currentUses` (gt, ge, lt, le, eq, ne)
  - `amount` (gt, ge, lt, le, eq, ne)
  - `balance` (gt, ge, lt, le, eq, ne)
  - `paypointLegal` (ne, eq, ct, nct)
  - `paypointDba` (ne, eq, ct, nct)
  - `orgName` (ne, eq, ct, nct, in, nin)
  - `externalPaypointID` (ct, nct, eq, ne)
  - `paypointId` (gt, lt, eq, ne)

Accepted comparison operators - enclosed between parentheses:

  - eq or empty => equal
  - gt => greater than
  - ge => greater or equal
  - lt => less than
  - le => less or equal
  - ne => not equal
  - ct => contains
  - nct => not contains
  - in => inside array separated by "|"
  - nin => not inside array separated by "|"
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListVcardsTransactionsOrg(OrgId) -> *payabli.VCardTransactionQueryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of virtual card transactions for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListVcardsTransactionsOrgRequest{
    FromRecord: payabli.Int(
        0,
    ),
    LimitRecord: payabli.Int(
        20,
    ),
    SortBy: payabli.String(
        "desc(CreatedOn)",
    ),
}
client.Query.ListVcardsTransactionsOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/vcardsTransactions/org/900123?parameters=transactionAmount(gt)=100&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/vcardsTransactions/org/900123?transactionAmount(gt)=100&limitRecord=20
</Info>

Accepted field names:

  - `identifier` (eq, ne, ct, nct)
  - `transactionType` (eq, ne, ct, nct)
  - `transactionStatus` (eq, ne, ct, nct, in, nin)
  - `transactionAmount` (eq, ne, gt, ge, lt, le, ct, nct)
  - `transactionCreatedOn` (eq, ne, gt, ge, lt, le)
  - `cardToken` (ct, nct, eq, ne)
  - `lastFour` (ct, nct, eq, ne)
  - `expirationDate` (ct, nct, eq, ne)
  - `mcc` (ct, nct, eq, ne)
  - `payoutId` (gt, lt, eq, ne)
  - `customerId` (gt, lt, eq, ne)
  - `vendorId` (gt, lt, eq, ne)
  - `miscData1` (ct, nct, eq, ne)
  - `miscData2` (ct, nct, eq, ne)
  - `currentUses` (gt, ge, lt, le, eq, ne)
  - `amount` (gt, ge, lt, le, eq, ne)
  - `balance` (gt, ge, lt, le, eq, ne)
  - `paypointLegal` (ne, eq, ct, nct)
  - `paypointDba` (ne, eq, ct, nct)
  - `orgName` (ne, eq, ct, nct, in, nin)
  - `externalPaypointID` (ct, nct, eq, ne)
  - `paypointId` (gt, lt, eq, ne)

Accepted comparison operators - enclosed between parentheses:

  - eq or empty => equal
  - gt => greater than
  - ge => greater or equal
  - lt => less than
  - le => less or equal
  - ne => not equal
  - ct => contains
  - nct => not contains
  - in => inside array separated by "|"
  - nin => not inside array separated by "|"
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Query.ListVcardsOrg(OrgId) -> *payabli.VCardQueryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of vcards (virtual credit cards) issued for an organization. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListVcardsOrgRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Query.ListVcardsOrg(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
Accepted field names:

  - `status` (eq, ne, ct, nct, sw, ew)
  - `createdAt` (gt, ge, lt, le, eq, ne)
  - `cardToken` (ct, nct, eq, ne)
  - `lastFour` (ct, nct, eq, ne)
  - `expirationDate` (ct, nct, eq, ne)
  - `payoutId` (eq, ne, gt, ge, lt, le)
  - `vendorId` (eq, ne, gt, ge, lt, le)
  - `miscData1` (ct, nct, eq, ne)
  - `miscData2` (ct, nct, eq, ne)
  - `currentUses` (gt, ge, lt, le, eq, ne)
  - `amount` (gt, ge, lt, le, eq, ne)
  - `balance` (gt, ge, lt, le, eq, ne)
  - `paypointLegal` (ne, eq, ct, nct)
  - `paypointDba` (ne, eq, ct, nct)
  - `orgName` (eq, ne, ct, nct, sw, ew)
  - `externalPaypointId` (ct, nct, eq, ne)
  - `paypointId` (eq, ne, gt, ge, lt, le)
  - `cardType` (eq, ne, gt, ge, lt, le)

Accepted comparison operators - enclosed between parentheses:

  - eq or empty => equal
  - gt => greater than
  - ge => greater or equal
  - lt => less than
  - le => less or equal
  - ne => not equal
  - ct => contains
  - nct => not contains
  - sw => starts with
  - ew => ends with
  - in => inside array separated by "|"
  - nin => not inside array separated by "|"
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocr
<details><summary><code>client.Ocr.OcrDocumentForm(TypeResult, request) -> *payabli.PayabliApiResponseOcr</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use this endpoint to upload a document file for OCR processing as `multipart/form-data`, with the file in a field named `file`. The accepted file formats include PDF, JPG, JPEG, PNG, and GIF. Specify the desired type of result (either 'bill' or 'invoice') in the path parameter `typeResult`. The response will contain the OCR processing results, including extracted data such as bill number, vendor information, bill items, and more. To send the file as a Base64-encoded string in a JSON body instead, use `ocrDocumentJson`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.OcrDocumentFormRequest{
    File: strings.NewReader(
        "",
    ),
}
client.Ocr.OcrDocumentForm(
    context.TODO(),
    "typeResult",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**typeResult:** `payabli.TypeResult` — The type of object to create in Payabli. Accepted values are `bill` and `invoice`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Ocr.OcrDocumentJson(TypeResult, request) -> *payabli.PayabliApiResponseOcr</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use this endpoint to submit a Base64-encoded image file for OCR processing. The accepted file formats include PDF, JPG, JPEG, PNG, and GIF. Specify the desired type of result (either 'bill' or 'invoice') in the path parameter `typeResult`. The response will contain the OCR processing results, including extracted data such as bill number, vendor information, bill items, and more.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.OcrDocumentJsonRequest{}
client.Ocr.OcrDocumentJson(
    context.TODO(),
    "typeResult",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**typeResult:** `payabli.TypeResult` — The type of object to create in Payabli. Accepted values are `bill` and `invoice`.
    
</dd>
</dl>

<dl>
<dd>

**ftype:** `*payabli.FileContentFtype` 
    
</dd>
</dl>

<dl>
<dd>

**filename:** `*string` — The name of the file to be uploaded
    
</dd>
</dl>

<dl>
<dd>

**furl:** `*string` — Optional URL link to the file
    
</dd>
</dl>

<dl>
<dd>

**fContent:** `*string` — Base64-encoded file content
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Notificationlogs
<details><summary><code>client.Notificationlogs.SearchNotificationLogs(request) -> []*payabli.NotificationLog</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search notification logs with filtering and pagination.
  - Start date and end date cannot be more than 30 days apart
  - Either `orgId` or `paypointId` must be provided

This endpoint requires the `notifications_create` OR `notifications_read` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.SearchNotificationLogsRequest{
    PageSize: payabli.Int(
        20,
    ),
    StartDate: payabli.MustParseDateTime(
        "2024-01-01T00:00:00Z",
    ),
    EndDate: payabli.MustParseDateTime(
        "2024-01-31T23:59:59Z",
    ),
    NotificationEvent: payabli.String(
        "approvedpayment",
    ),
    Succeeded: payabli.Bool(
        true,
    ),
    OrgId: payabli.Int64(
        int64(900123),
    ),
}
client.Notificationlogs.SearchNotificationLogs(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pageSize:** `*payabli.Pagesize` — Number of records on each response page.
    
</dd>
</dl>

<dl>
<dd>

**page:** `*int` — The page number to retrieve. Defaults to 1 if not provided.
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `time.Time` — The start date for the search. Can't be more than 30 days before `endDate`.
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `time.Time` — The end date for the search. Can't be more than 30 days after `startDate`.
    
</dd>
</dl>

<dl>
<dd>

**notificationEvent:** `*string` — The event to filter by, such as `approvedpayment`. Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**succeeded:** `*bool` — Filter by delivery outcome. Set to `false` to return only failed notifications.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `*int64` — The ID of the organization to filter by. Either `orgId` or `paypointId` is required.
    
</dd>
</dl>

<dl>
<dd>

**paypointId:** `*int64` — The ID of the paypoint to filter by. Either `orgId` or `paypointId` is required.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Notificationlogs.GetNotificationLog(Uuid) -> *payabli.NotificationLogDetail</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get detailed information for a specific notification log entry.
This endpoint requires the `notifications_create` OR `notifications_read` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Notificationlogs.GetNotificationLog(
    context.TODO(),
    "550e8400-e29b-41d4-a716-446655440000",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `string` — The notification log entry.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Notificationlogs.RetryNotificationLog(Uuid) -> *payabli.NotificationRetryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retry sending a specific notification.

**Permissions:** notifications_create
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Notificationlogs.RetryNotificationLog(
    context.TODO(),
    "550e8400-e29b-41d4-a716-446655440000",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `string` — Unique id
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Notificationlogs.BulkRetryNotificationLogs(request) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retry sending multiple notifications (maximum 50 IDs).
This is an async process, so use the search endpoint again to check the notification status.

This endpoint requires the `notifications_create` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := []string{
    "string",
    "string",
}
client.Notificationlogs.BulkRetryNotificationLogs(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `payabli.BulkRetryRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Device
<details><summary><code>client.Device.Challenge(Entry) -> *payabli.DeviceChallengeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates a one-time, 6-digit verification code for activating a
semi-integrated card-present device in a paypoint. This endpoint is
for AXIUM devices only. After calling this endpoint, an operator
enters the returned code on the device's terminal, along with a
device name, to register the device to the paypoint resolved from
`{entry}`.

A code expires 5 minutes after it's issued. A paypoint can have several
codes active at once — for example, when activating a batch of devices —
and a code binds to whichever device enters it first.

Authenticate with an OAuth2 bearer token that has the `device_registry` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Device.Challenge(
    context.TODO(),
    "8cfec329267",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Device.UpdateStatus(Entry, DeviceId, request) -> *payabli.DeviceLifecycleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deactivates or activates a semi-integrated or standalone device that
Payabli manages, such as an AXIUM device. Set `deviceStatus` to `0` to
deactivate the device, or to `1` to activate it again.

A deactivated device keeps its registration and history, but it refuses
new sales and authorizations with error `E7070`. You can deactivate a
device that's `Active` or `Pending`, and activate a device that's
`Inactive`. Any other change returns `409`.

To remove a device from its paypoint for good, unregister it instead.
See [Manage AXIUM devices](/guides/pay-in-developer-devices-axium-manage).

Requires one of the `device_operation`, `device_update`, or
`pos_create` permissions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.DeviceStatusRequest{
    DeviceStatus: 0,
}
client.Device.UpdateStatus(
    context.TODO(),
    "8cfec329267",
    "499585-389fj484-3jcj8hj3",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**deviceId:** `string` — The device's ID.
    
</dd>
</dl>

<dl>
<dd>

**deviceStatus:** `int` 

The status to move the device to:

- `0`: Inactive. Deactivates the device.
- `1`: Active. Activates a deactivated device.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Device.Unregister(Entry, DeviceId) -> *payabli.DeviceLifecycleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts unregistering a semi-integrated or standalone device that
Payabli manages, such as an AXIUM device. You can unregister a device
that's `Active` or `Inactive`.

Payabli sends the unregister command to the device and moves it to
`Unregistering` (`4`). The device can't take payments from this point.
When the device next connects and confirms, it moves to `Unregistered`
(`5`). If the device will never connect again, for example because it's
lost, use
[Force unregister a device](/developers/api-reference/device/force-unregister-device)
to move it to `Unregistered`.

You can't undo an unregistration. To use the device again, register it
with a new activation code. Payabli adds it as a new device with a new
`deviceId`.

Sending this request for a device that's already `Unregistering` or
`Unregistered` changes nothing and returns `200` with the device's
current status.

Requires one of the `device_delete` or `pos_delete` permissions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Device.Unregister(
    context.TODO(),
    "8cfec329267",
    "499585-389fj484-3jcj8hj3",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**deviceId:** `string` — The device's ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Device.ForceUnregister(Entry, DeviceId) -> *payabli.DeviceLifecycleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finishes unregistering a device that's stuck in `Unregistering` (`4`)
without waiting for the device to confirm. Use it only for a device you
no longer have, for example because it's lost. The device moves to
`Unregistered` (`5`), and its credentials are revoked right away. The
device can't be activated again, the same as after a normal
unregistration. To use it again, register it with a new activation
code. If you still have the device, keep it connected so it can confirm
the unregistration instead.

Start the unregistration with
[Unregister a device](/developers/api-reference/device/unregister-device)
first. A device in any other status returns `409`.

Requires one of the `device_delete` or `pos_delete` permissions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Device.ForceUnregister(
    context.TODO(),
    "8cfec329267",
    "499585-389fj484-3jcj8hj3",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**deviceId:** `string` — The device's ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## TapToPay
<details><summary><code>client.Taptopay.ActivationChallenge(request) -> *payabli.TapToPayActivationChallengeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Issues a short-lived activation code for a Tap to Pay device in the
`Pending` state. This endpoint is for Tap to Pay devices only.
Deliver the code to the device to complete activation.

A code is valid for 30 minutes after it's issued. Calling this
endpoint again for the same device before the code expires returns
the same code, with `alreadyIssued` set to `true`, instead of
generating a new one. A new code is only generated when no valid
code exists.

Authenticate with an OAuth2 bearer token that has the `pos_create`
permission. See [Accept Tap to Pay payments](/guides/pay-in-developer-tap-to-pay)
for the full integration guide.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.TapToPayActivationChallengeRequest{
    Entry: "8cfec329267",
    DeviceId: "499585-389fj484-3jcj8hj3",
}
client.Taptopay.ActivationChallenge(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` 
    
</dd>
</dl>

<dl>
<dd>

**deviceId:** `string` — The device identifier (`poiId`) returned when the device was registered.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## DeviceOrder
<details><summary><code>client.DeviceOrder.GetDeviceOrderingEnabled(Entry) -> *payabli.DeviceOrderEnabledResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Checks whether device ordering is enabled for an organization or
paypoint. Call this first, and hide device ordering from your users
when `enabled` is `false`.

This endpoint always returns `200`. If you aren't authorized for the
entry, it returns `false`, so you can't use it to check whether an
entry exists.

This endpoint requires one of the `deviceorder_read` or `pos_read` permissions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.DeviceOrder.GetDeviceOrderingEnabled(
    context.TODO(),
    "8cfec329267",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.DeviceOrder.GetDeviceOrderCatalog() -> *payabli.DeviceOrderCatalogResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the devices you can order, the available payment options, the
shipping carriers Payabli uses, and the URL of the terms the buyer must
accept before you submit an order.

This endpoint requires the `deviceorder_read` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.DeviceOrder.GetDeviceOrderCatalog(
    context.TODO(),
)
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.DeviceOrder.GetDeviceOrderRecipients() -> *payabli.DeviceOrderRecipientsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the organizations and paypoints you can order devices for.
Partners see their own organizations and everything beneath them.

This endpoint requires the `deviceorder_read` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.DeviceOrder.GetDeviceOrderRecipients(
    context.TODO(),
)
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.DeviceOrder.SubmitDeviceOrder(request) -> *payabli.DeviceOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Places a device order. Payabli prices every line from the device
catalog, so the request carries no amounts and no card data.

After you place the order, its `payment.paymentStatus` is `Pending`.
Collect the card with the embedded component and pay for the order
with `POST /DeviceOrder/{orderNumber}/pay`.

This endpoint requires an `Idempotency-Key` header. If you send the
same key again, Payabli returns the original order instead of creating
a new one.

This endpoint requires the `deviceorder_create` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.SubmitDeviceOrderRequest{
    IdempotencyKey: "a3f1c9e2-order-2026-10-16",
    EntryName: payabli.String(
        "8cfec329267",
    ),
    Lines: []*payabli.DeviceOrderLine{
        &payabli.DeviceOrderLine{
            DeviceProfileId: int64(67),
            Quantity: 1,
        },
    },
    BillTo: &payabli.DeviceOrderAddress{
        Line1: "123 Main St",
        City: "Austin",
        State: "TX",
        Zip: "78701",
        Country: payabli.String(
            "US",
        ),
    },
    ShipTo: &payabli.DeviceOrderAddress{
        Line1: "123 Main St",
        City: "Austin",
        State: "TX",
        Zip: "78701",
        Country: payabli.String(
            "US",
        ),
    },
    ContactName: payabli.String(
        "Jordan Smith",
    ),
    ContactEmail: "jordan.smith@example.com",
    ContactPhone: payabli.String(
        "5555550100",
    ),
    PaymentOption: payabli.DeviceOrderPaymentOptionPayNow.Ptr(),
    TermsAccepted: true,
    PayInline: payabli.Bool(
        true,
    ),
}
client.DeviceOrder.SubmitDeviceOrder(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `string` 

A unique ID that you generate for each order, 1 to 100 characters
long. If you send a request again with the same key, Payabli
returns the original order instead of creating a duplicate.
    
</dd>
</dl>

<dl>
<dd>

**organizationId:** `*int64` 

The ID of the organization the devices are for. Required for an
organization-level order. When you send `entryName`, you can omit it,
and Payabli uses the paypoint's parent organization.
    
</dd>
</dl>

<dl>
<dd>

**entryName:** `*string` 

The entry name of the paypoint the devices are for. Omit it for an
organization-level order. Payabli matches the entry name without regard
to letter case or leading and trailing spaces. The request returns `400`
with the message `Recipient not found.` when the entry name doesn't
exist or belongs to someone else, matches more than one paypoint, isn't
in the organization you sent in `organizationId`, or is longer than 255
characters.
    
</dd>
</dl>

<dl>
<dd>

**lines:** `[]*payabli.DeviceOrderLine` 

The devices and quantities to order. Each device can appear only once,
so use `quantity` to order more than one unit. An order can include up
to 100 units in total.
    
</dd>
</dl>

<dl>
<dd>

**billTo:** `*payabli.DeviceOrderAddress` — The billing address for the order.
    
</dd>
</dl>

<dl>
<dd>

**shipTo:** `*payabli.DeviceOrderAddress` — The address to ship the devices to.
    
</dd>
</dl>

<dl>
<dd>

**contactName:** `*string` — The name of the contact person for the order.
    
</dd>
</dl>

<dl>
<dd>

**contactEmail:** `string` 

The contact email for the order. Payabli sends the order
confirmation and the payment receipt to this address.
    
</dd>
</dl>

<dl>
<dd>

**contactPhone:** `*string` 

The contact phone number for the order. When you send a value, it
must contain 7 to 15 digits, optionally starting with `+`. Spaces,
parentheses, periods, and hyphens are ignored.
    
</dd>
</dl>

<dl>
<dd>

**paymentOption:** `*payabli.DeviceOrderPaymentOption` 
    
</dd>
</dl>

<dl>
<dd>

**termsAccepted:** `bool` 

Confirms that the person placing the order accepted the terms at the
catalog's `termsUrl`. Must be `true`. Show the terms to that person and
send `true` only after they accept. Payabli records who placed the
order and when.
    
</dd>
</dl>

<dl>
<dd>

**payInline:** `*bool` 

Set to `true` when you pay for the order with
`POST /DeviceOrder/{orderNumber}/pay` right after you place it. Payabli
then sends the order confirmation email after the payment is approved,
instead of when you place the order. When it's `false` or omitted,
Payabli sends the confirmation email when you place the order.

If you set this to `true` and the order is paid some other way,
Payabli sends only the payment receipt and no confirmation email.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.DeviceOrder.GetDeviceOrder(OrderNumber) -> *payabli.DeviceOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a device order, including its lines, payment details,
shipment tracking, and history.

Every order response includes `allowedNextStates`, the statuses you can
move the order to from its current status. Use it to decide what to
show your users, instead of building the order lifecycle into your code.

This endpoint requires the `deviceorder_read` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.DeviceOrder.GetDeviceOrder(
    context.TODO(),
    "DO-000035",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderNumber:** `string` — The order number.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.DeviceOrder.PayDeviceOrder(OrderNumber, request) -> *payabli.DeviceOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Pays a `PayNow` order by card. First, load the embedded component with
your own public token and `temporaryToken: true` to collect the card.
Then send the temporary token ID it returns as `storedMethodId`. This
endpoint accepts cards only.

A temporary token can be used only once, even when the card is
declined. If the card is declined, this endpoint returns `402` and the
order isn't affected. Tokenize the card again and call this endpoint
with the new ID. Don't place the order again.

This endpoint requires the `deviceorder_create` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.PayDeviceOrderRequest{
    StoredMethodId: "5084e643-a817-438c-adce-aed156326aae-854468",
}
client.DeviceOrder.PayDeviceOrder(
    context.TODO(),
    "DO-000035",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderNumber:** `string` — The order number.
    
</dd>
</dl>

<dl>
<dd>

**storedMethodId:** `string` 

The temporary token ID that the embedded component returns in
`referenceId`. A temporary token can be used only once, even when the
card is declined. After a decline, tokenize the card again and send the
new ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.DeviceOrder.CancelDeviceOrder(OrderNumber, request) -> *payabli.DeviceOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancels a device order that's still `Placed`, meaning it isn't paid
yet. For any other status, this endpoint returns `409`.

To cancel an order that's already paid, contact Payabli. Payabli
reverses the charge before it cancels a paid order. If Payabli can't
reverse the charge, the order stays `Paid`.

This endpoint requires the `deviceorder_update` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CancelDeviceOrderRequest{
    Reason: payabli.String(
        "Ordered the wrong device",
    ),
}
client.DeviceOrder.CancelDeviceOrder(
    context.TODO(),
    "DO-000036",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderNumber:** `string` — The order number.
    
</dd>
</dl>

<dl>
<dd>

**reason:** `*string` — An optional reason for canceling the order.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cloud
<details><summary><code>client.Cloud.AddDevice(Entry, request) -> *payabli.AddDeviceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Register a cloud device to an entrypoint. See [Devices Quickstart](/developers/developer-guides/devices-quickstart#devices-quickstart) for a complete guide.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.DeviceEntry{
    Description: payabli.String(
        "Front Desk POS",
    ),
    RegistrationCode: payabli.String(
        "YS7DS5",
    ),
}
client.Cloud.AddDevice(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — Description or name for the device. This can be anything, but Payabli recommends entering the name of the paypoint, or some other easy to identify descriptor. If you have several devices for one paypoint, you can give them descriptions like "Cashier 1" and "Cashier 2", or "Front Desk" and "Back Office"
    
</dd>
</dl>

<dl>
<dd>

**registrationCode:** `*string` 

The device registration code or serial number, depending on the model.

- Ingenico devices: This is the activation code that's displayed on the device screen during setup.

- PAX A920 device: This code is the serial number on the back of the device.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Cloud.RemoveDevice(Entry, DeviceId) -> *payabli.RemoveDeviceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a cloud device from an entrypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Cloud.RemoveDevice(
    context.TODO(),
    "8cfec329267",
    "499585-389fj484-3jcj8hj3",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**deviceId:** `string` — ID of the cloud device.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Cloud.HistoryDevice(Entry, DeviceId) -> *payabli.CloudQueryApiResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the registration history for a device.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Cloud.HistoryDevice(
    context.TODO(),
    "8cfec329267",
    "499585-389fj484-3jcj8hj3",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**deviceId:** `string` — ID of the cloud device.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Cloud.ListDevice(Entry) -> *payabli.CloudQueryApiResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use [List devices by paypoint](/developers/api-reference/get-list-of-devices-for-a-paypoint) instead, which supports filters, sorting, and pagination.

Get a list of cloud devices registered to an entrypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListDeviceRequest{}
client.Cloud.ListDevice(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**forceRefresh:** `*bool` — When `true`, the request retrieves an updated list of devices from the processor instead of returning a cached list of devices.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## LineItem
<details><summary><code>client.LineItem.AddItem(Entry, request) -> *payabli.PayabliApiResponse6</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds products and services to an entrypoint's catalog. These are used as line items for invoicing and transactions. In the response, "responseData" displays the item's code.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.AddItemRequest{
    Body: &payabli.LineItem{
        ItemCommodityCode: payabli.String(
            "010",
        ),
        ItemCost: 12.45,
        ItemDescription: payabli.String(
            "Deposit for materials",
        ),
        ItemMode: payabli.Int(
            0,
        ),
        ItemProductCode: payabli.String(
            "M-DEPOSIT",
        ),
        ItemProductName: payabli.String(
            "Materials deposit",
        ),
        ItemQty: 1,
        ItemUnitOfMeasure: payabli.String(
            "SqFt",
        ),
    },
}
client.LineItem.AddItem(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — A unique ID you can include to prevent duplicating objects or transactions if a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.LineItem` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LineItem.GetItem(LineItemId) -> *payabli.LineItemQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets an item by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.LineItem.GetItem(
    context.TODO(),
    700,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lineItemId:** `int` — ID for the line item (also known as a product, service, or item).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LineItem.UpdateItem(LineItemId, request) -> *payabli.PayabliApiResponse6</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an item.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.LineItem{
    ItemCost: 12.45,
    ItemQty: 1,
}
client.LineItem.UpdateItem(
    context.TODO(),
    700,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lineItemId:** `int` — ID for the line item (also known as a product, service, or item).
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.LineItem` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LineItem.DeleteItem(LineItemId) -> *payabli.DeleteItemResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes an item.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.LineItem.DeleteItem(
    context.TODO(),
    700,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lineItemId:** `int` — ID for the line item (also known as a product, service, or item).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LineItem.ListLineItems(Entry) -> *payabli.QueryResponseItems</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a list of line items and their details from an entrypoint. Line items are also known as items, products, and services. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListLineItemsRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.LineItem.ListLineItems(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query
<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20

</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**

  - `categories` (ct, nct)
  - `code` (ne, eq, ct, nct)
  - `commodityCode` (ne, eq, ct, nct)
  - `createdDate` (gt, ge, lt, le, eq, ne)
  - `description` (ne, eq, ct, nct)
  - `externalPaypointID` (ct, nct, ne, eq)
  - `mode` (eq, ne)
  - `name` (ne, eq, ct, nct)
  - `orgName` (ne, eq, ct, nct)
  - `paypointDba` (ne, eq, ct, nct)
  - `paypointId` (ne, eq)
  - `paypointLegal` (ne, eq, ct, nct)
  - `quantity` (gt, ge, lt, le, eq, ne)
  - `uom` (ne, eq, ct, nct)
  - `updatedDate` (gt, ge, lt, le, eq, ne)
  - `value` (gt, ge, lt, le, eq, ne)

Accepted comparison operators - enclosed between parentheses:

- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: name(ct)=john return all records with name containing john
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Businesses
<details><summary><code>client.Businesses.ListBusinesses() -> *payabli.ListBusinessesEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists businesses with optional filtering and pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListBusinessesBusinessesRequest{
    Limit: payabli.Int(
        1,
    ),
    Page: payabli.Int(
        1,
    ),
}
client.Businesses.ListBusinesses(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**status:** `*string` — Filter by business status.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Filter by legal name.
    
</dd>
</dl>

<dl>
<dd>

**merchantCatCode:** `*string` — Filter by merchant category code.
    
</dd>
</dl>

<dl>
<dd>

**legalStructure:** `*string` — Filter by legal structure.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` — Number of results per page.
    
</dd>
</dl>

<dl>
<dd>

**page:** `*int` — Page number to return.
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — Field to sort by.
    
</dd>
</dl>

<dl>
<dd>

**sortOrder:** `*string` — Sort direction.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Businesses.CreateBusiness(request) -> *payabli.BusinessCreatedEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a business, the legal entity behind a paypoint. New businesses
start in `Draft`. Set `parentReference` to the organization 
the business belongs to, or omit it to use the organization your
credential belongs to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CreateBusinessRequest{
    ExternalId: payabli.String(
        "rg-001",
    ),
    LegalName: "Rose Gardens LLC",
    LegalStructure: payabli.CreateBusinessRequestLegalStructureLlc.Ptr(),
    Website: payabli.String(
        "https://example.com",
    ),
    MerchantCatCode: payabli.String(
        "5814",
    ),
    Phone: []string{
        "3055551212",
    },
    Emails: []string{
        "ops@example.com",
    },
    LegalAddress: &payabli.LegalAddress{
        AddressLine1: "200 Sesame Blvd",
        AddressLine2: payabli.String(
            "Suite 150",
        ),
        CityLocality: "New York",
        StateProvince: "NY",
        PostalCode: "10001",
        Country: "US",
    },
    PaymentMethods: []*payabli.BusinessPaymentMethod{
        &payabli.BusinessPaymentMethod{
            Type: payabli.String(
                "bank_account",
            ),
            Name: payabli.String(
                "Operating account",
            ),
            FinancialInstitution: payabli.String(
                "Bank of Example",
            ),
            OwnerType: payabli.String(
                "business",
            ),
            AccountType: payabli.String(
                "checking",
            ),
            AccountNumber: payabli.String(
                "123456789",
            ),
            RoutingNumber: payabli.String(
                "021000021",
            ),
            Usage: []string{
                "deposits",
                "billing",
            },
            IsDefault: payabli.Bool(
                true,
            ),
        },
        &payabli.BusinessPaymentMethod{
            Type: payabli.String(
                "bank_account",
            ),
            Name: payabli.String(
                "Payout account",
            ),
            FinancialInstitution: payabli.String(
                "Bank of Example",
            ),
            OwnerType: payabli.String(
                "business",
            ),
            AccountType: payabli.String(
                "checking",
            ),
            AccountNumber: payabli.String(
                "987654321",
            ),
            RoutingNumber: payabli.String(
                "021000021",
            ),
            Usage: []string{
                "payOutFunding",
            },
            IsDefault: payabli.Bool(
                false,
            ),
        },
    },
    TaxReference: payabli.String(
        "477498993",
    ),
    ParentReference: payabli.String(
        "8cfec329267",
    ),
}
client.Businesses.CreateBusiness(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*payabli.CreateBusinessRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Businesses.GetBusiness(BusinessReference) -> *payabli.BusinessDetailEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a business by reference. Sensitive fields such as `taxReference` are masked.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Businesses.GetBusiness(
    context.TODO(),
    "019fed1a-3d6e-75d3-a81e-cba3874b0a55",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**businessReference:** `string` — The business reference (`businessUuid`).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Businesses.DeactivateBusiness(BusinessReference, request) -> *payabli.BusinessDeactivatedEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deactivates a business. This is a soft delete: the business moves to
`Deactivated` and the record is kept.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.DeactivateBusinessRequest{
    Reason: payabli.String(
        "Duplicate record",
    ),
}
client.Businesses.DeactivateBusiness(
    context.TODO(),
    "019fed33-615d-77b6-afaa-46e7ac9bf36e",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**businessReference:** `string` — The business reference (`businessUuid`).
    
</dd>
</dl>

<dl>
<dd>

**reason:** `*string` — Optional reason for deactivation (max 500 characters).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Businesses.UpdateBusiness(BusinessReference, request) -> *payabli.BusinessUpdatedEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a partial update to a business. Send only the fields you want
to change. To change the business's legal address, send
`legalAddress` with the parts you want to change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UpdateBusinessRequest{
    Website: payabli.String(
        "https://example.org",
    ),
}
client.Businesses.UpdateBusiness(
    context.TODO(),
    "019fed1a-3d6e-75d3-a81e-cba3874b0a55",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**businessReference:** `string` — The business reference (`businessUuid`).
    
</dd>
</dl>

<dl>
<dd>

**externalId:** `*string` — Your own identifier for the business.
    
</dd>
</dl>

<dl>
<dd>

**legalName:** `*string` — The registered legal name of the business.
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — A free-text description of the business.
    
</dd>
</dl>

<dl>
<dd>

**legalStructure:** `*payabli.UpdateBusinessRequestLegalStructure` — The business's legal structure. Accepts the same values as create, and normalizes to a canonical value on read.
    
</dd>
</dl>

<dl>
<dd>

**stockSymbol:** `*string` — The stock ticker symbol, if the business is publicly traded.
    
</dd>
</dl>

<dl>
<dd>

**incorporationState:** `*string` — The state where the business is incorporated.
    
</dd>
</dl>

<dl>
<dd>

**taxIdCountry:** `*string` — The country that issued the business's tax identifier.
    
</dd>
</dl>

<dl>
<dd>

**establishedDate:** `*time.Time` — The date the business was established.
    
</dd>
</dl>

<dl>
<dd>

**numberOfEmployees:** `*int` — The number of employees.
    
</dd>
</dl>

<dl>
<dd>

**annualRevenue:** `*float64` — The business's annual revenue.
    
</dd>
</dl>

<dl>
<dd>

**website:** `*string` — The business's website URL.
    
</dd>
</dl>

<dl>
<dd>

**merchantCatCode:** `*string` — The merchant category code (MCC) that classifies the business.
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `*string` — The business's time zone.
    
</dd>
</dl>

<dl>
<dd>

**phone:** `[]string` — Phone numbers for the business.
    
</dd>
</dl>

<dl>
<dd>

**emails:** `[]string` — Email addresses for the business.
    
</dd>
</dl>

<dl>
<dd>

**operatingSeasons:** `[]*payabli.UpdateBusinessRequestOperatingSeasonsItem` — The seasons the business operates in. Values are case-insensitive on input and returned capitalized.
    
</dd>
</dl>

<dl>
<dd>

**legalAddress:** `*payabli.LegalAddressUpdate` 

Changes to the business's legal address. Send only the parts you
want to change, and Payabli merges them over the stored legal
address. A request that sends `addressDetails` returns `400`. An
explicit `"addressDetails": null` is accepted.
    
</dd>
</dl>

<dl>
<dd>

**paymentMethods:** `[]*payabli.BusinessPaymentMethod` — The bank accounts and cards attached to the business.
    
</dd>
</dl>

<dl>
<dd>

**customData:** `map[string]any` 

Key-value data to merge into the business's stored `customData`.
Payabli stores the applicant's answers to a boarding template's
custom questions under the `templateAnswers` key.

When you update a business, Payabli merges `customData` into the
stored value, following JSON Merge Patch (RFC 7396). Keys you
don't send are kept at every depth, and nested objects merge key
by key. Strings, numbers, Boolean values, and arrays replace the
stored value, and arrays aren't merged. Send a key as `null` to
delete it, such as `{"crmId": null}`. A `customData` that isn't
an object, such as an array, replaces the stored value whole.
Leave out `customData` to keep it as is.

The `customData` you send can be up to 65,536 bytes serialized.
The limit applies to the request, not to the merged result.
    
</dd>
</dl>

<dl>
<dd>

**isForeignOwned:** `*bool` — Whether the business is foreign-owned.
    
</dd>
</dl>

<dl>
<dd>

**isTaxExempt:** `*bool` — Whether the business is tax-exempt.
    
</dd>
</dl>

<dl>
<dd>

**taxExemptClassification:** `*string` — The business's tax-exempt classification, such as `501(c)(3)`.
    
</dd>
</dl>

<dl>
<dd>

**processingMetrics:** `*payabli.ProcessingMetrics` 
    
</dd>
</dl>

<dl>
<dd>

**payoutMetrics:** `*payabli.PayoutMetrics` 
    
</dd>
</dl>

<dl>
<dd>

**license:** `*string` — The business's license number.
    
</dd>
</dl>

<dl>
<dd>

**licenseState:** `*string` — The state that issued the business's license.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Businesses.GetBusinessUnmasked(BusinessReference) -> *payabli.BusinessDetailEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a business by reference with sensitive fields unmasked.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Businesses.GetBusinessUnmasked(
    context.TODO(),
    "019fed1a-3d6e-75d3-a81e-cba3874b0a55",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**businessReference:** `string` — The business reference (`businessUuid`).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Businesses.ListBusinessAddresses(BusinessReference) -> *payabli.BusinessAddressListEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the business's legal address and the addresses that belong to
each of its locations (paypoints). Only locations that have their own
addresses are listed, oldest first. The response isn't paged.

To change the legal address, use
[Update a business](/developers/api-reference/businesses/update-a-business)
with `legalAddress`. To manage one location's addresses, use
[Replace a paypoint's addresses](/developers/api-reference/paypoints/replace-paypoint-addresses).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Businesses.ListBusinessAddresses(
    context.TODO(),
    "019fed1a-3d6e-75d3-a81e-cba3874b0a55",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**businessReference:** `string` — The business reference (`businessUuid`).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Businesses.ListBusinessPeople(BusinessReference) -> *payabli.BusinessPersonListEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the people linked to a business, each with the relationship's role, ownership, and relationship-scoped contact details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Businesses.ListBusinessPeople(
    context.TODO(),
    "019fed1a-3d6e-75d3-a81e-cba3874b0a55",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**businessReference:** `string` — The business reference (`businessUuid`).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Businesses.LinkBusinessPerson(BusinessReference, request) -> *payabli.BusinessPersonEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Links an existing person to a business, setting the relationship's role, ownership, primary-controller flag, contact fields, and addresses.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.LinkBusinessPersonRequest{
    PersonReference: "01a0014d-ce1a-7110-9bac-c4c59647a88d",
    PersonType: payabli.PersonTypeOwner.Ptr(),
    OwnershipPercentage: payabli.Float64(
        100,
    ),
    IsPrimaryController: payabli.Bool(
        true,
    ),
    IsSigner: payabli.Bool(
        true,
    ),
    Title: payabli.String(
        "CEO",
    ),
    PrimaryEmail: payabli.String(
        "contact@example.com",
    ),
    SecondaryEmail: payabli.String(
        "contact.alt@example.net",
    ),
    PrimaryPhoneNumber: payabli.String(
        "3055551212",
    ),
    SecondaryPhoneNumber: payabli.String(
        "3055559876",
    ),
    BillingAddress: &payabli.PersonAddressRequest{
        AddressLine1: payabli.String(
            "123 Main Street",
        ),
        CityLocality: payabli.String(
            "Miami",
        ),
        StateProvince: payabli.String(
            "FL",
        ),
        PostalCode: payabli.String(
            "33101",
        ),
        Country: payabli.String(
            "US",
        ),
        Type: payabli.PersonAddressTypeBilling.Ptr(),
    },
    MailingAddress: &payabli.PersonAddressRequest{
        AddressLine1: payabli.String(
            "456 Oak Avenue",
        ),
        CityLocality: payabli.String(
            "Miami",
        ),
        StateProvince: payabli.String(
            "FL",
        ),
        PostalCode: payabli.String(
            "33102",
        ),
        Country: payabli.String(
            "US",
        ),
        Type: payabli.PersonAddressTypeMailing.Ptr(),
    },
}
client.Businesses.LinkBusinessPerson(
    context.TODO(),
    "019fed1a-3d6e-75d3-a81e-cba3874b0a55",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**businessReference:** `string` — The business reference (`businessUuid`).
    
</dd>
</dl>

<dl>
<dd>

**personReference:** `string` — The reference of the person to link.
    
</dd>
</dl>

<dl>
<dd>

**personType:** `*payabli.PersonType` — The person's role on the business.
    
</dd>
</dl>

<dl>
<dd>

**ownershipPercentage:** `*float64` — The person's ownership percentage (0 to 100). Required when `personType` is `Owner`, and must be omitted for every other role. If the combined ownership would exceed 100%, the link is rejected with a `400`.
    
</dd>
</dl>

<dl>
<dd>

**isPrimaryController:** `*bool` — Whether the person is the business's primary controller.
    
</dd>
</dl>

<dl>
<dd>

**isSigner:** `*bool` 

Whether the person signs the business's boarding applications. Only an
owner can be the signer. Setting `isSigner` to `true` on a person with
another `personType` returns `400` with the message
`Only an owner can be the signer.` A business has one signer. Setting
`isSigner` to `true` on one person removes it from every other person
linked to the business.
    
</dd>
</dl>

<dl>
<dd>

**title:** `*string` 

The person's job title at this business, such as `CEO` or
`Managing Member`, from 1 to 100 characters. A person linked to more than
one business can have a different title at each one. A blank value is
treated as not sent.
    
</dd>
</dl>

<dl>
<dd>

**primaryEmail:** `*string` — The relationship's primary email address.
    
</dd>
</dl>

<dl>
<dd>

**secondaryEmail:** `*string` — The relationship's secondary email address.
    
</dd>
</dl>

<dl>
<dd>

**primaryPhoneNumber:** `*string` — The relationship's primary phone number.
    
</dd>
</dl>

<dl>
<dd>

**secondaryPhoneNumber:** `*string` — The relationship's secondary phone number.
    
</dd>
</dl>

<dl>
<dd>

**billingAddress:** `*payabli.PersonAddressRequest` — The billing address for the relationship.
    
</dd>
</dl>

<dl>
<dd>

**mailingAddress:** `*payabli.PersonAddressRequest` — The mailing address for the relationship.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Businesses.GetBusinessPerson(BusinessReference, PersonReference) -> *payabli.BusinessPersonEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single business-person link by the person's reference.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Businesses.GetBusinessPerson(
    context.TODO(),
    "019fed1a-3d6e-75d3-a81e-cba3874b0a55",
    "01a0014d-ce1a-7110-9bac-c4c59647a88d",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**businessReference:** `string` — The business reference (`businessUuid`).
    
</dd>
</dl>

<dl>
<dd>

**personReference:** `string` — The person reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Businesses.UnlinkBusinessPerson(BusinessReference, PersonReference) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes the link between a person and a business. The person record itself isn't deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Businesses.UnlinkBusinessPerson(
    context.TODO(),
    "019fed1a-3d6e-75d3-a81e-cba3874b0a55",
    "01a0014d-ce1a-7110-9bac-c4c59647a88d",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**businessReference:** `string` — The business reference (`businessUuid`).
    
</dd>
</dl>

<dl>
<dd>

**personReference:** `string` — The person reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Businesses.UpdateBusinessPerson(BusinessReference, PersonReference, request) -> *payabli.BusinessPersonEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a partial update to a business-person link. Send only the fields you want to change; omitted fields are kept.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UpdateBusinessPersonRequest{
    IsPrimaryController: payabli.Bool(
        true,
    ),
    PrimaryEmail: payabli.String(
        "updated.contact@example.com",
    ),
}
client.Businesses.UpdateBusinessPerson(
    context.TODO(),
    "019fed1a-3d6e-75d3-a81e-cba3874b0a55",
    "01a0014d-ce1a-7110-9bac-c4c59647a88d",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**businessReference:** `string` — The business reference (`businessUuid`).
    
</dd>
</dl>

<dl>
<dd>

**personReference:** `string` — The person reference.
    
</dd>
</dl>

<dl>
<dd>

**personType:** `*payabli.PersonType` — The person's role on the business.
    
</dd>
</dl>

<dl>
<dd>

**ownershipPercentage:** `*float64` — The person's ownership percentage (0 to 100).
    
</dd>
</dl>

<dl>
<dd>

**isPrimaryController:** `*bool` — Whether the person is the business's primary controller.
    
</dd>
</dl>

<dl>
<dd>

**isSigner:** `*bool` 

Whether the person signs the business's boarding applications. Only an
owner can be the signer. Setting `isSigner` to `true` on a person with
another `personType` returns `400` with the message
`Only an owner can be the signer.` Changing the signer's `personType`
away from `Owner` returns the same error. Setting it to `true` removes
it from every other person linked to the business. Setting it to
`false` leaves the business with no signer until you set another one.
    
</dd>
</dl>

<dl>
<dd>

**title:** `*string` 

The person's job title at this business, from 1 to 100 characters. Updating it changes the title
for this business only. Omitting it, or sending `null` or a blank value,
keeps the stored title. You can replace a title, but you can't clear it.
    
</dd>
</dl>

<dl>
<dd>

**primaryEmail:** `*string` — The relationship's primary email address.
    
</dd>
</dl>

<dl>
<dd>

**secondaryEmail:** `*string` — The relationship's secondary email address.
    
</dd>
</dl>

<dl>
<dd>

**primaryPhoneNumber:** `*string` — The relationship's primary phone number.
    
</dd>
</dl>

<dl>
<dd>

**secondaryPhoneNumber:** `*string` — The relationship's secondary phone number.
    
</dd>
</dl>

<dl>
<dd>

**billingAddress:** `*payabli.PersonAddressRequest` — The billing address for the relationship.
    
</dd>
</dl>

<dl>
<dd>

**mailingAddress:** `*payabli.PersonAddressRequest` — The mailing address for the relationship.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## People
<details><summary><code>client.People.ListPeople() -> *payabli.ListPeopleEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists people with optional filtering and pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListPeoplePeopleRequest{
    Limit: payabli.Int(
        1,
    ),
    Page: payabli.Int(
        1,
    ),
}
client.People.ListPeople(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `*string` — Filter by name (partial match).
    
</dd>
</dl>

<dl>
<dd>

**email:** `*string` — Filter by email (partial match).
    
</dd>
</dl>

<dl>
<dd>

**verificationStatus:** `*string` — Comma-separated verification status filter.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` — Number of results per page.
    
</dd>
</dl>

<dl>
<dd>

**page:** `*int` — Page number to return.
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — Field to sort by.
    
</dd>
</dl>

<dl>
<dd>

**sortOrder:** `*string` — Sort direction.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.People.CreatePerson(request) -> *payabli.PersonDetailEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a person, an individual associated with a business such as an
owner, director, or signer. Include a `businessRelationship` object to
link the person to a business on create; the business reference, role
(`personType`), and `ownershipPercentage` go inside that object.

A person's job `title` and whether they're the signer (`isSigner`) also
belong to the business link, so send them inside `businessRelationship`.
A top-level `title` returns a `400` with the message
`title moved into the businessRelationship object; send them there instead of at the top level.`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CreatePersonRequest{
    FirstName: "Marcus",
    MiddleName: payabli.String(
        "James",
    ),
    LastName: "Delgado",
    PrimaryEmail: payabli.String(
        "marcus.delgado@example.com",
    ),
    SecondaryEmail: payabli.String(
        "m.delgado@example.net",
    ),
    PrimaryPhoneNumber: payabli.String(
        "3055551212",
    ),
    SecondaryPhoneNumber: payabli.String(
        "3055559876",
    ),
    DateOfBirth: payabli.String(
        "1985-03-14",
    ),
    Ssn: payabli.String(
        "412-55-9021",
    ),
    Nationality: payabli.String(
        "US",
    ),
    DriversLicenseNumber: payabli.String(
        "D1234567",
    ),
    DriversLicenseState: payabli.String(
        "FL",
    ),
    ExternalId: payabli.String(
        "person-001",
    ),
    CustomData: map[string]any{
        "department": "finance",
    },
    Addresses: []*payabli.PersonAddressRequest{
        &payabli.PersonAddressRequest{
            AddressLine1: payabli.String(
                "123 Main Street",
            ),
            AddressLine2: payabli.String(
                "Suite 400",
            ),
            CityLocality: payabli.String(
                "Miami",
            ),
            StateProvince: payabli.String(
                "FL",
            ),
            PostalCode: payabli.String(
                "33101",
            ),
            Country: payabli.String(
                "US",
            ),
            Type: payabli.PersonAddressTypeLegal.Ptr(),
        },
    },
    IdentificationDocuments: []*payabli.IdentificationDocumentRequest{
        &payabli.IdentificationDocumentRequest{
            Type: payabli.String(
                "passport",
            ),
            Number: payabli.String(
                "X1234567",
            ),
            IssuingCountry: payabli.String(
                "US",
            ),
            ExpirationDate: payabli.String(
                "2030-06-30",
            ),
        },
    },
    BusinessRelationship: &payabli.BusinessRelationshipRequest{
        BusinessReference: "019fed1a-3d6e-75d3-a81e-cba3874b0a55",
        PersonType: payabli.PersonTypeOwner.Ptr(),
        OwnershipPercentage: payabli.Float64(
            100,
        ),
        IsPrimaryController: payabli.Bool(
            true,
        ),
        IsSigner: payabli.Bool(
            true,
        ),
        Title: payabli.String(
            "CEO",
        ),
        PrimaryEmail: payabli.String(
            "contact@example.com",
        ),
        SecondaryEmail: payabli.String(
            "contact.alt@example.net",
        ),
        PrimaryPhoneNumber: payabli.String(
            "3055551212",
        ),
        SecondaryPhoneNumber: payabli.String(
            "3055559876",
        ),
        BillingAddress: &payabli.PersonAddressRequest{
            AddressLine1: payabli.String(
                "123 Main Street",
            ),
            CityLocality: payabli.String(
                "Miami",
            ),
            StateProvince: payabli.String(
                "FL",
            ),
            PostalCode: payabli.String(
                "33101",
            ),
            Country: payabli.String(
                "US",
            ),
            Type: payabli.PersonAddressTypeBilling.Ptr(),
        },
        MailingAddress: &payabli.PersonAddressRequest{
            AddressLine1: payabli.String(
                "456 Oak Avenue",
            ),
            CityLocality: payabli.String(
                "Miami",
            ),
            StateProvince: payabli.String(
                "FL",
            ),
            PostalCode: payabli.String(
                "33102",
            ),
            Country: payabli.String(
                "US",
            ),
            Type: payabli.PersonAddressTypeMailing.Ptr(),
        },
    },
}
client.People.CreatePerson(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**firstName:** `string` — The person's first name.
    
</dd>
</dl>

<dl>
<dd>

**middleName:** `*string` — The person's middle name.
    
</dd>
</dl>

<dl>
<dd>

**lastName:** `string` — The person's last name.
    
</dd>
</dl>

<dl>
<dd>

**primaryEmail:** `*string` — The person's primary email address.
    
</dd>
</dl>

<dl>
<dd>

**secondaryEmail:** `*string` — The person's secondary email address.
    
</dd>
</dl>

<dl>
<dd>

**primaryPhoneNumber:** `*string` — The person's primary phone number.
    
</dd>
</dl>

<dl>
<dd>

**secondaryPhoneNumber:** `*string` — The person's secondary phone number.
    
</dd>
</dl>

<dl>
<dd>

**dateOfBirth:** `*string` — The person's date of birth (`YYYY-MM-DD`).
    
</dd>
</dl>

<dl>
<dd>

**ssn:** `*string` — The person's US Social Security Number, in `XXX-XX-XXXX` or `XXXXXXXXX` format. Applies when `nationality` is `US`, and needed to validate a US owner. Create doesn't enforce it. For any other nationality, send `nationalIdNumber` and `nationalIdIssuer` instead.
    
</dd>
</dl>

<dl>
<dd>

**nationality:** `*string` — The person's nationality, as a two-letter ISO 3166-1 alpha-2 country code. Needed to validate an owner, but create doesn't enforce it. Nationality selects which identity number applies. `US` uses `ssn`, and any other value uses `nationalIdNumber` and `nationalIdIssuer`.
    
</dd>
</dl>

<dl>
<dd>

**nationalIdNumber:** `*string` — The person's national identification number, for an individual whose `nationality` is not `US`. Send it with `nationalIdIssuer` when `nationality` is non-US. Create doesn't enforce it.
    
</dd>
</dl>

<dl>
<dd>

**nationalIdIssuer:** `*string` — The authority that issued the national ID, for example the two-letter country code. Send it with `nationalIdNumber` when `nationality` is non-US. Create doesn't enforce it.
    
</dd>
</dl>

<dl>
<dd>

**driversLicenseNumber:** `*string` — The person's driver's license number.
    
</dd>
</dl>

<dl>
<dd>

**driversLicenseState:** `*string` — The two-letter state code for the driver's license.
    
</dd>
</dl>

<dl>
<dd>

**externalId:** `*string` — Your own identifier for the person.
    
</dd>
</dl>

<dl>
<dd>

**customData:** `map[string]any` 

Arbitrary key-value data you attach to the person. Payabli
stores an owner's answers to a boarding template's custom
questions under the `templateAnswers` key.
    
</dd>
</dl>

<dl>
<dd>

**addresses:** `[]*payabli.PersonAddressRequest` — Postal addresses associated with the person.
    
</dd>
</dl>

<dl>
<dd>

**identificationDocuments:** `[]*payabli.IdentificationDocumentRequest` — Government-issued identification documents for the person.
    
</dd>
</dl>

<dl>
<dd>

**businessRelationship:** `*payabli.BusinessRelationshipRequest` 

Links the person to a business as you create them. The link's role,
ownership, primary-controller flag, contact fields, and addresses go here.
These relationship contact fields are separate from the person's own
top-level contact fields above.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.People.GetPerson(PersonReference) -> *payabli.PersonDetailEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a person by reference. Sensitive fields such as `ssn` are masked.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.People.GetPerson(
    context.TODO(),
    "01a0014d-ce1a-7110-9bac-c4c59647a88d",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**personReference:** `string` — The person reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.People.UpdatePerson(PersonReference, request) -> *payabli.PersonUpdatedEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a partial update to a person. Send only the fields you want to change.

A person's job title belongs to their business link, not the person. Sending `title` in any form, including `null`, returns a `400` with the message `title moved to the business relationship; update it with PATCH /api/v2/businesses/{businessReference}/people/{personReference}.`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UpdatePersonRequest{
    PrimaryPhoneNumber: payabli.String(
        "3055550199",
    ),
}
client.People.UpdatePerson(
    context.TODO(),
    "01a0014d-ce1a-7110-9bac-c4c59647a88d",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**personReference:** `string` — The person reference.
    
</dd>
</dl>

<dl>
<dd>

**firstName:** `*string` — The person's first name.
    
</dd>
</dl>

<dl>
<dd>

**middleName:** `*string` — The person's middle name.
    
</dd>
</dl>

<dl>
<dd>

**lastName:** `*string` — The person's last name.
    
</dd>
</dl>

<dl>
<dd>

**primaryEmail:** `*string` — The person's primary email address.
    
</dd>
</dl>

<dl>
<dd>

**secondaryEmail:** `*string` — The person's secondary email address.
    
</dd>
</dl>

<dl>
<dd>

**primaryPhoneNumber:** `*string` — The person's primary phone number.
    
</dd>
</dl>

<dl>
<dd>

**secondaryPhoneNumber:** `*string` — The person's secondary phone number.
    
</dd>
</dl>

<dl>
<dd>

**nationality:** `*string` — The person's nationality, as a two-letter ISO 3166-1 alpha-2 country code. Nationality selects which identity number applies — `US` uses `ssn`, and any other value uses `nationalIdNumber` and `nationalIdIssuer`.
    
</dd>
</dl>

<dl>
<dd>

**nationalIdIssuer:** `*string` — The authority that issued the national ID, used when `nationality` is not `US`.
    
</dd>
</dl>

<dl>
<dd>

**driversLicenseNumber:** `*string` — The person's driver's license number.
    
</dd>
</dl>

<dl>
<dd>

**driversLicenseState:** `*string` — The two-letter state code for the driver's license.
    
</dd>
</dl>

<dl>
<dd>

**externalId:** `*string` — Your own identifier for the person.
    
</dd>
</dl>

<dl>
<dd>

**customData:** `map[string]any` 

Key-value data to merge into the person's stored `customData`.
Payabli stores an owner's answers to a boarding template's
custom questions under the `templateAnswers` key.

When you update a person, Payabli merges `customData` into the
stored value, following JSON Merge Patch (RFC 7396). Keys you
don't send are kept at every depth, and nested objects merge key
by key. Strings, numbers, Boolean values, and arrays replace the
stored value, and arrays aren't merged. Send a key as `null` to
delete it, such as `{"crmId": null}`. A `customData` that isn't
an object, such as an array, replaces the stored value whole.
Leave out `customData` to keep it as is.

The `customData` you send can be up to 65,536 bytes serialized.
The limit applies to the request, not to the merged result.
    
</dd>
</dl>

<dl>
<dd>

**addresses:** `[]*payabli.PersonAddressRequest` — Postal addresses associated with the person.
    
</dd>
</dl>

<dl>
<dd>

**identificationDocuments:** `[]*payabli.IdentificationDocumentRequest` — Government-issued identification documents for the person.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.People.GetPersonUnmasked(PersonReference) -> *payabli.PersonDetailEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a person by reference with sensitive fields unmasked.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.People.GetPersonUnmasked(
    context.TODO(),
    "01a0014d-ce1a-7110-9bac-c4c59647a88d",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**personReference:** `string` — The person reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.People.SearchPeople(request) -> *payabli.PeopleSearchEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Searches for people by identity attributes during boarding. The search
covers every business in your organization, so use it to find a person
before you create them again. To read the people already on a
paypoint's business, use a standard `GET` instead.
Provide at least one of `firstName` or `lastName`. Each result has a
`matchScore` showing how closely it matches, and an external identity
vendor can enrich the results. Each result's `dateOfBirth` is masked.
To get the full value, use the unmasked search.
Requires the `people_read` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.SearchPeopleRequest{
    Entry: "8cfec329267",
    OrgId: int64(900123),
    Body: &payabli.PeopleSearchRequest{
        Unknown: map[string]any{
            "firstName": "Marcus",
            "lastName": "Delgado",
        },
    },
}
client.People.SearchPeople(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The entry name of your organization, from `OrgEntryName` on the organization. With a paypoint's entry name instead, the search covers only that paypoint's business.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int64` — The ID of your organization.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.PeopleSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.People.SearchPeopleUnmasked(request) -> *payabli.PeopleSearchEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Searches for people by identity attributes during boarding, and returns
each result's `dateOfBirth` unmasked. The query parameters, request
body, and other response fields match the standard people search.
Provide at least one of `firstName` or `lastName`.
Requires the `people_read_sensitive` permission. The standard search
requires `people_read`, which isn't enough for this endpoint. A caller
without `people_read_sensitive` gets `403 Forbidden` with an empty
response body.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.SearchPeopleUnmaskedRequest{
    Entry: "8cfec329267",
    OrgId: int64(900123),
    Body: &payabli.PeopleSearchRequest{
        Unknown: map[string]any{
            "firstName": "Marcus",
            "lastName": "Delgado",
        },
    },
}
client.People.SearchPeopleUnmasked(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The entry name of your organization, from `OrgEntryName` on the organization. With a paypoint's entry name instead, the search covers only that paypoint's business.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int64` — The ID of your organization.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.PeopleSearchRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Paypoints
<details><summary><code>client.Paypoints.ListPaypoints() -> *payabli.ListPaypointsEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists paypoints with optional filtering and pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListPaypointsPaypointsRequest{
    Limit: payabli.Int(
        1,
    ),
    Page: payabli.Int(
        1,
    ),
}
client.Paypoints.ListPaypoints(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**businessReference:** `*string` — Filter by the business the paypoint belongs to.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*string` — Filter by paypoint status. One of `active`, `inactive`, `suspended`, or `closed`. Any other value, including `pending`, returns `400`.
    
</dd>
</dl>

<dl>
<dd>

**search:** `*string` — Free-text search across paypoints.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` — Number of results per page.
    
</dd>
</dl>

<dl>
<dd>

**page:** `*int` — Page number to return.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Paypoints.CreatePaypoint(request) -> *payabli.PaypointCreatedEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a paypoint. New paypoints start in `pending`. Provide exactly
one of `businessReference` (an existing business) or `business` (to
create the business inline).

To give the location its own addresses, such as the `physical`
address where it operates, send `addresses`. A location without its
own `physical` address uses the business's legal address.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CreatePaypointPaypointsRequest{
    CreatePaypointWithBusinessReference: &payabli.CreatePaypointWithBusinessReference{
        PaypointType: payabli.String(
            "merchant",
        ),
        DoingBusinessAs: "Rose Gardens",
        Description: payabli.String(
            "Boutique flower shop",
        ),
        Website: payabli.String(
            "https://example.com",
        ),
        CustomerServicePhone: payabli.String(
            "3055551212",
        ),
        CustomerServiceEmail: payabli.String(
            "support@example.com",
        ),
        Timezone: payabli.String(
            "America/New_York",
        ),
        BusinessReference: "019fed1a-3d6e-75d3-a81e-cba3874b0a55",
    },
}
client.Paypoints.CreatePaypoint(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*payabli.CreatePaypointPaypointsRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Paypoints.GetPaypoint(PaypointReference) -> *payabli.PaypointDetailEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a paypoint by reference.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Paypoints.GetPaypoint(
    context.TODO(),
    "019ff064-c690-7679-a73e-688418aadc7c",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paypointReference:** `string` — The paypoint reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Paypoints.UpdatePaypoint(PaypointReference, request) -> *payabli.PaypointUpdatedEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a partial update to a paypoint. Send only the fields you want to change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UpdatePaypointRequest{
    Description: payabli.String(
        "Updated description",
    ),
}
client.Paypoints.UpdatePaypoint(
    context.TODO(),
    "019ff064-c690-7679-a73e-688418aadc7c",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paypointReference:** `string` — The paypoint reference.
    
</dd>
</dl>

<dl>
<dd>

**paypointType:** `*string` — The paypoint type, for example `merchant`.
    
</dd>
</dl>

<dl>
<dd>

**doingBusinessAs:** `*string` — The name the paypoint does business as (DBA).
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — A free-text description of the paypoint.
    
</dd>
</dl>

<dl>
<dd>

**website:** `*string` — The paypoint's website URL.
    
</dd>
</dl>

<dl>
<dd>

**customerServicePhone:** `*string` — The customer service phone number.
    
</dd>
</dl>

<dl>
<dd>

**customerServiceEmail:** `*string` — The customer service email address.
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `*string` — The paypoint's time zone.
    
</dd>
</dl>

<dl>
<dd>

**externalId:** `*string` — Your own identifier for the paypoint.
    
</dd>
</dl>

<dl>
<dd>

**customData:** `map[string]any` — Arbitrary key-value data you attach to the paypoint.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Paypoints.GetPaypointAddresses(PaypointReference) -> *payabli.PaypointAddressSetEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a location's own addresses and the address Payabli uses for
the location. `locationAddress` is the location's own complete
`physical` address, or else the business's complete legal address.
`locationSource` says which one it is.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Paypoints.GetPaypointAddresses(
    context.TODO(),
    "019ff3a8-2c41-7b0e-9d52-6e1f0c84a7b3",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paypointReference:** `string` — The paypoint reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Paypoints.ReplacePaypointAddresses(PaypointReference, request) -> *payabli.PaypointAddressSetEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces all of a location's own addresses with the `addresses` you
send. Send an empty array to remove them all. Sending the same set
again changes nothing.

A location can have from 0 to 5 addresses, with at most one of each
type, and each address must be complete. A location can't have a
`legal` address, because the legal address belongs to the business.

Changing the location's `physical` address changes the address
Payabli uses for the location, including on printed checks and for
payouts. If the location's business is deactivated, the request
returns `409`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ReplacePaypointAddressesRequest{
    Addresses: []*payabli.PaypointAddressRequest{
        &payabli.PaypointAddressRequest{
            Type: payabli.PaypointAddressTypePhysical,
            Location: payabli.BusinessAddressLocationRetail.Ptr(),
            AddressLine1: "88 Greenwich St",
            CityLocality: "New York",
            StateProvince: "NY",
            PostalCode: "10006",
            Country: "US",
        },
        &payabli.PaypointAddressRequest{
            Type: payabli.PaypointAddressTypeMailing,
            AddressLine1: "PO Box 1234",
            CityLocality: "New York",
            StateProvince: "NY",
            PostalCode: "10008",
            Country: "US",
        },
    },
}
client.Paypoints.ReplacePaypointAddresses(
    context.TODO(),
    "019ff3a8-2c41-7b0e-9d52-6e1f0c84a7b3",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paypointReference:** `string` — The paypoint reference.
    
</dd>
</dl>

<dl>
<dd>

**addresses:** `[]*payabli.PaypointAddressRequest` 

From 0 to 5 addresses, with at most one of each type. This set
replaces all of the location's own addresses. Send an empty array to
remove them all.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Paypoints.DeletePaypointAddresses(PaypointReference) -> *payabli.PaypointAddressSetEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes all of a location's own addresses. The location then uses the
business's legal address. If the location's business is deactivated,
the request returns `409`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Paypoints.DeletePaypointAddresses(
    context.TODO(),
    "019ff3a8-2c41-7b0e-9d52-6e1f0c84a7b3",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paypointReference:** `string` — The paypoint reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations
<details><summary><code>client.Organizations.ListOrganizations() -> *payabli.ListPaypointsEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists organizations with optional filtering and pagination. Only
organizations are returned. Other paypoints never appear in this list.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListOrganizationsOrganizationsRequest{
    BusinessReference: payabli.String(
        "6e2b9d14-7a3c-4f58-b1e6-0c9d3a5f8e27",
    ),
}
client.Organizations.ListOrganizations(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**businessReference:** `*string` — Filter by the business the organization belongs to.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*string` — Filter by organization status. One of `active`, `inactive`, `suspended`, or `closed`. Any other value returns `400`.
    
</dd>
</dl>

<dl>
<dd>

**search:** `*string` — Free-text search across organizations.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` — Number of results per page.
    
</dd>
</dl>

<dl>
<dd>

**page:** `*int` — Page number to return.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.CreateOrganization(request) -> *payabli.PaypointCreatedEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an organization. Provide exactly one of `business` (to create
the business inline, recommended) or `businessReference` (an existing
business). In intelligent boarding, an organization is a kind of paypoint, so the
request takes the paypoint create fields except `paypointType`. Payabli
sets the organization type itself. An organization isn't underwritten,
so only the fields needed to create the records are required. New
organizations start in `pending`. If you don't set
`parentPaypointReference`, the organization nests under the
organization your credential belongs to. Returns `409` if an
organization with the same `externalId` already exists.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CreateOrganizationOrganizationsRequest{
    CreateOrganizationWithInlineBusiness: &payabli.CreateOrganizationWithInlineBusiness{
        DoingBusinessAs: "PropertyManager Pro",
        Description: payabli.String(
            "Property management software partner",
        ),
        Website: payabli.String(
            "https://example.com",
        ),
        CustomerServicePhone: payabli.String(
            "3055551212",
        ),
        CustomerServiceEmail: payabli.String(
            "support@example.com",
        ),
        Timezone: payabli.String(
            "America/New_York",
        ),
        ExternalId: payabli.String(
            "pmp-org-001",
        ),
        Business: &payabli.CreateBusinessRequest{
            ExternalId: payabli.String(
                "pmp-biz-001",
            ),
            LegalName: "PropertyManager Pro LLC",
            LegalStructure: payabli.CreateBusinessRequestLegalStructureLlc.Ptr(),
        },
    },
}
client.Organizations.CreateOrganization(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*payabli.CreateOrganizationOrganizationsRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.GetOrganization(OrganizationReference) -> *payabli.PaypointDetailEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves an organization by reference.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organizations.GetOrganization(
    context.TODO(),
    "a8806f02-23b3-4f6d-bba3-42e1b94326ea",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationReference:** `string` — The organization reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.UpdateOrganization(OrganizationReference, request) -> *payabli.PaypointUpdatedEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a partial update to an organization. Send only the fields you want to change. You can't change an organization's type. If you send `paypointType`, the request ignores it and doesn't return an error.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UpdateOrganizationRequest{
    Description: payabli.String(
        "Updated description",
    ),
}
client.Organizations.UpdateOrganization(
    context.TODO(),
    "a8806f02-23b3-4f6d-bba3-42e1b94326ea",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationReference:** `string` — The organization reference.
    
</dd>
</dl>

<dl>
<dd>

**doingBusinessAs:** `*string` — The name the organization does business as (DBA).
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — A free-text description of the organization.
    
</dd>
</dl>

<dl>
<dd>

**website:** `*string` — The organization's website URL.
    
</dd>
</dl>

<dl>
<dd>

**customerServicePhone:** `*string` — The customer service phone number.
    
</dd>
</dl>

<dl>
<dd>

**customerServiceEmail:** `*string` — The customer service email address.
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `*string` — The organization's time zone, as an IANA identifier such as `America/Chicago`.
    
</dd>
</dl>

<dl>
<dd>

**externalId:** `*string` — Your own identifier for the organization.
    
</dd>
</dl>

<dl>
<dd>

**customData:** `map[string]any` — Arbitrary key-value data you attach to the organization.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Payment methods
<details><summary><code>client.PaymentMethods.ListPaymentMethods() -> *payabli.ListPaymentMethodsEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists payment methods with optional filtering and pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListPaymentMethodsPaymentMethodsRequest{
    Limit: payabli.Int(
        1,
    ),
    Page: payabli.Int(
        1,
    ),
}
client.PaymentMethods.ListPaymentMethods(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**accountOwner:** `*string` — Filter by the entity that owns the payment method.
    
</dd>
</dl>

<dl>
<dd>

**ownerType:** `*payabli.PaymentMethodOwnerType` — Filter by owner type.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*string` — Filter by payment method status.
    
</dd>
</dl>

<dl>
<dd>

**type_:** `*string` — Filter by payment method type.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` — Number of results per page.
    
</dd>
</dl>

<dl>
<dd>

**page:** `*int` — Page number to return.
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — Field to sort by.
    
</dd>
</dl>

<dl>
<dd>

**sortOrder:** `*string` — Sort direction.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentMethods.CreatePaymentMethods(request) -> *payabli.PaymentMethodsCreatedEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates one or more payment methods for an entity in a single call.
Set each payment method's `accountOwner` to the entity it belongs to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CreatePaymentMethodsRequest{
    Data: []*payabli.CreatePaymentMethodRequest{
        &payabli.CreatePaymentMethodRequest{
            Type: payabli.CreatePaymentMethodRequestTypeBankAccount,
            AccountOwner: "019fed1a-3d6e-75d3-a81e-cba3874b0a55",
            OwnerType: payabli.PaymentMethodOwnerTypeBusiness,
            Nickname: payabli.String(
                "Operating account",
            ),
            FinancialInstitution: payabli.String(
                "Bank of Example",
            ),
            AccountType: "checking",
            AccountNumber: "123456789",
            RoutingNumber: "021000021",
            Usage: []payabli.PaymentMethodUsage{
                payabli.PaymentMethodUsageDeposits,
                payabli.PaymentMethodUsageBilling,
            },
        },
    },
}
client.PaymentMethods.CreatePaymentMethods(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**data:** `[]*payabli.CreatePaymentMethodRequest` — The payment methods to create.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentMethods.GetPaymentMethod(PaymentMethodReference) -> *payabli.PaymentMethodDetailEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a payment method by reference. Sensitive fields such as the account and routing numbers are masked.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.PaymentMethods.GetPaymentMethod(
    context.TODO(),
    "019ff142-454b-7721-96a3-c8628b9d568f",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paymentMethodReference:** `string` — The payment method reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentMethods.DeactivatePaymentMethod(PaymentMethodReference) -> *payabli.PaymentMethodDeactivatedEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deactivates a payment method. This is a soft delete: the payment
method moves to `INACTIVE` and the record is kept.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.PaymentMethods.DeactivatePaymentMethod(
    context.TODO(),
    "019ff142-454b-7721-96a3-c8628b9d568f",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paymentMethodReference:** `string` — The payment method reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PaymentMethods.UpdatePaymentMethod(PaymentMethodReference, request) -> *payabli.PaymentMethodUpdatedEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a partial update to a payment method. Send only the fields you
want to change. Only payment methods in `PENDING` status can be updated.
Once a payment method is active, change it through the bank account
change process instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UpdatePaymentMethodRequest{
    Nickname: payabli.String(
        "Primary operating account",
    ),
    Usage: []payabli.PaymentMethodUsage{
        payabli.PaymentMethodUsageDeposits,
        payabli.PaymentMethodUsageBilling,
    },
}
client.PaymentMethods.UpdatePaymentMethod(
    context.TODO(),
    "019ff142-454b-7721-96a3-c8628b9d568f",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paymentMethodReference:** `string` — The payment method reference.
    
</dd>
</dl>

<dl>
<dd>

**nickname:** `*string` — An optional label for the payment method.
    
</dd>
</dl>

<dl>
<dd>

**financialInstitution:** `*string` — The bank or financial institution that holds the account.
    
</dd>
</dl>

<dl>
<dd>

**accountType:** `*string` — The account type, for example `checking` or `savings`.
    
</dd>
</dl>

<dl>
<dd>

**accountNumber:** `*string` — The bank account number.
    
</dd>
</dl>

<dl>
<dd>

**routingNumber:** `*string` — The bank routing number.
    
</dd>
</dl>

<dl>
<dd>

**usage:** `[]*payabli.PaymentMethodUsage` — What the payment method is used for. Provide at least one value.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Boarding templates
<details><summary><code>client.BoardingTemplates.ListTemplates() -> *payabli.ListTemplatesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the boarding templates an organization owns, plus templates
inherited from ancestor organizations. Scope the listing with the
required `orgId` query parameter. You can filter by `status`, `name`,
`slug`, `orgName`, and `inherited`, and page through results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListTemplatesBoardingTemplatesRequest{
    OrgId: 900123,
}
client.BoardingTemplates.ListTemplates(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier of the organization to list templates for.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*payabli.TemplateStatus` — Filter by template status.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Filter by exact template name.
    
</dd>
</dl>

<dl>
<dd>

**slug:** `*string` — Filter by exact template slug.
    
</dd>
</dl>

<dl>
<dd>

**orgName:** `*string` — Filter by exact owning organization name.
    
</dd>
</dl>

<dl>
<dd>

**inherited:** `*bool` — Filter by whether the template is inherited from an ancestor organization.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before collecting the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The maximum number of records to return. Use `0` or a negative value to return all records.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.BoardingTemplates.GetTemplate(Uuid) -> *payabli.Template</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a boarding template by UUID, including its current content version.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.BoardingTemplates.GetTemplate(
    context.TODO(),
    "019ff129-d393-7761-9a31-e5afe85b4081",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `string` — The template's UUID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.BoardingTemplates.ArchiveTemplate(Uuid) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Archives a boarding template by UUID. Archiving is a soft delete: the
template stays readable with `status: archived`, so archiving an
already-archived template returns `409`, not another success. Unknown
templates return `404`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.BoardingTemplates.ArchiveTemplate(
    context.TODO(),
    "019ff129-d393-7761-9a31-e5afe85b4081",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `string` — The template's UUID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.BoardingTemplates.GetTemplateVersion(Uuid, VersionUuid) -> *payabli.TemplateVersion</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a specific immutable content version of a template.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.BoardingTemplates.GetTemplateVersion(
    context.TODO(),
    "019ff129-d393-7761-9a31-e5afe85b4081",
    "019ff129-d396-74c4-86da-ae3d082d7ef9",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `string` — The template's UUID.
    
</dd>
</dl>

<dl>
<dd>

**versionUuid:** `string` — The version's UUID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Applications
<details><summary><code>client.Applications.ListApplications() -> *payabli.ListApplicationsEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists boarding applications with pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListApplicationsApplicationsRequest{}
client.Applications.ListApplications(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `*int` — The page number to return, starting at 1.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` — The number of applications per page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.CreateApplication(request) -> *payabli.ApplicationEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a boarding application for a business. The business must
already have a paypoint. New applications start in `draft`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CreateApplicationRequest{
    BusinessReference: "019fed1a-3d6e-75d3-a81e-cba3874b0a55",
    ExternalId: payabli.String(
        "APP-2025-0417",
    ),
    Tags: []string{
        "priority",
    },
}
client.Applications.CreateApplication(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**businessReference:** `string` — The reference of the business to board. The business must have a paypoint.
    
</dd>
</dl>

<dl>
<dd>

**paypointReference:** `*string` — The reference of the paypoint to board. Defaults to the business's paypoint when omitted.
    
</dd>
</dl>

<dl>
<dd>

**externalId:** `*string` — An optional identifier from your own system.
    
</dd>
</dl>

<dl>
<dd>

**entityType:** `*string` — The type of entity being boarded.
    
</dd>
</dl>

<dl>
<dd>

**requestTemplate:** `*string` — The reference of the boarding template to apply. Send one on every application. Payabli assigns the underwriting policy from the template, so a submitted application without one fails in review.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `[]string` — Optional labels for the application.
    
</dd>
</dl>

<dl>
<dd>

**representatives:** `[]*payabli.RepresentativeInput` — The sales or service representatives assigned to the application.
    
</dd>
</dl>

<dl>
<dd>

**configurations:** `map[string]any` — Opaque application-level configuration. Null when not supplied.
    
</dd>
</dl>

<dl>
<dd>

**services:** `*payabli.RequestedServices` — The services to request on the application.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.GetApplication(RequestsReference) -> *payabli.ApplicationEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a boarding application by reference.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Applications.GetApplication(
    context.TODO(),
    "3f3caa7b-bdfe-4bf1-814b-30d54859247c",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestsReference:** `string` — The application reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.UpdateApplication(RequestsReference, request) -> *payabli.ApplicationEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a partial update to a boarding application. Send only the fields you want to change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UpdateApplicationRequest{
    ExternalId: payabli.String(
        "APP-2025-0417-REV2",
    ),
    Tags: []string{
        "priority",
        "expedited",
    },
}
client.Applications.UpdateApplication(
    context.TODO(),
    "3f3caa7b-bdfe-4bf1-814b-30d54859247c",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestsReference:** `string` — The application reference.
    
</dd>
</dl>

<dl>
<dd>

**externalId:** `*string` — An optional identifier from your own system.
    
</dd>
</dl>

<dl>
<dd>

**entityType:** `*string` — The type of entity being boarded.
    
</dd>
</dl>

<dl>
<dd>

**requestTemplate:** `*string` — The reference of the boarding template to apply.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `[]string` — Optional labels for the application.
    
</dd>
</dl>

<dl>
<dd>

**representatives:** `[]*payabli.RepresentativeInput` — The sales or service representatives assigned to the application.
    
</dd>
</dl>

<dl>
<dd>

**configurations:** `map[string]any` — Opaque application-level configuration.
    
</dd>
</dl>

<dl>
<dd>

**services:** `*payabli.RequestedServices` — The services to request on the application. Replaces the whole `services` object, so send every service you want to keep. Leave it out to keep the current services.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.ValidateApplication(RequestsReference) -> *payabli.ValidationResultEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Checks whether the records linked to an application (the business, its people, and its payment methods) include everything the application's requested services need. The response lists any missing or invalid fields by section. Validation doesn't change the application, and it doesn't return a validation token. The request has no body.

One owner on the application must be the signer, flagged with `isSigner` on their business link. If no one is flagged, the `people` section returns a `missingFields` entry with `field` set to `people.isSigner`, `label` set to `Signer`, and `reason` set to `required — choose the person who signs the application`. The signer rule isn't reported when the application has no people.

The `people` section also checks ownership. At least one person must be the primary controller, flagged with `isPrimaryController`. If no one is, the entry has `field` set to `people.isPrimaryController`, `label` set to `Primary Controller`, and `reason` set to `required — at least one principal must be designated`. Unless the business's `legalStructure` is `government` or `non-profit`, at least one owner must have an `ownershipPercentage` of 25 or more. If no one does, the entry has `field` set to `people.ownershipPercentage`, `label` set to `Qualifying Owner`, and `reason` set to `at least one principal must have an ownership stake of 25% or more`.

Validation also reports required documents that have nothing uploaded. See [List application document requirements](/developers/api-reference/applications/list-application-document-requirements). The bank statement requirement appears in the `business` section, with `field` set to `documents.bankStatement`. A person document appears in the `people` section, with `field` set to `people.{personReference}.` followed by the requirement's `fieldPath`, such as `people.01a0014d-ce1a-7110-9bac-c4c59647a88d.person.documents.w9`. Submit doesn't enforce document requirements.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Applications.ValidateApplication(
    context.TODO(),
    "3f3caa7b-bdfe-4bf1-814b-30d54859247c",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestsReference:** `string` — The application reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.SubmitApplication(RequestsReference, request) -> *payabli.TransitionResultEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Submits a draft application for review. Your integration (the applicant) calls this after the business, its people, payment methods, and services are in place. Verification then runs automatically.

The application must have a signer: an owner flagged with `isSigner` on their business link, or one you name in `signer.personReference`. Payabli records the signer's identity from their person record and business link, so update those before you submit. The `signer` object carries the signature details, and every submit needs `signer.signature` and `signer.signatureType`, even when you send `signer.signedDocumentReference`.

If `signer`, `signer.signature`, or `signer.signatureType` is missing or blank, the request fails with `400` and the error `VALIDATION_ERROR`. If the application has no signer, the request fails with `422` and the error `SIGNER_REQUIRED`. If `signer.personReference` names a person who isn't an owner, the request fails with `422` and the error `SIGNER_NOT_OWNER`. If the application isn't a draft, the request fails with `409` and the error `BIZ_004`, before any signer check. If `signer.reportedSignerIp` isn't a single valid IPv4 or IPv6 address, the request fails with `400` and the error `VALIDATION_ERROR`, and the application isn't submitted.

Submit doesn't check every rule that [validate](/developers/api-reference/applications/validate-an-application) reports, such as the primary controller and ownership rules. Validate the application and resolve its missing fields before you submit.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.SubmitApplicationRequest{
    Signer: &payabli.SubmitSigner{
        PersonReference: payabli.String(
            "01a0014d-ce1a-7110-9bac-c4c59647a88d",
        ),
        Signature: "Marcus J Delgado",
        SignatureType: payabli.SignatureTypeType,
        Acceptance: payabli.Bool(
            true,
        ),
        PciAttestation: payabli.Bool(
            true,
        ),
        ReportedSignerIp: payabli.String(
            "203.0.113.7",
        ),
    },
}
client.Applications.SubmitApplication(
    context.TODO(),
    "3f3caa7b-bdfe-4bf1-814b-30d54859247c",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestsReference:** `string` — The application reference.
    
</dd>
</dl>

<dl>
<dd>

**signer:** `*payabli.SubmitSigner` — The signature details for the application's signer, and optionally which person signs.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.ProvideDocuments(RequestsReference) -> *payabli.TransitionResultEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks the documents that Payabli requested during review as provided, when the application is in `pendingdocuments`. It returns the application to review. The request has no body.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Applications.ProvideDocuments(
    context.TODO(),
    "3f3caa7b-bdfe-4bf1-814b-30d54859247c",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestsReference:** `string` — The application reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.ProvideResponse(RequestsReference) -> *payabli.TransitionResultEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks the information that Payabli requested during review as provided, when the application is in `pendingresponse`. It returns the application to review. The request has no body.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Applications.ProvideResponse(
    context.TODO(),
    "3f3caa7b-bdfe-4bf1-814b-30d54859247c",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestsReference:** `string` — The application reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.WithdrawApplication(RequestsReference, request) -> *payabli.TransitionResultEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Withdraws a boarding application. The response returns the application's
new status and the actions now allowed on it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.WithdrawApplicationRequest{
    Reason: payabli.String(
        "Duplicate application",
    ),
}
client.Applications.WithdrawApplication(
    context.TODO(),
    "3f3caa7b-bdfe-4bf1-814b-30d54859247c",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestsReference:** `string` — The application reference.
    
</dd>
</dl>

<dl>
<dd>

**reason:** `*string` — An optional reason for the withdrawal, recorded in the status history.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.GetApplicationHistory(RequestsReference) -> *payabli.StatusHistoryEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the status transition history of a boarding application, oldest first. History records changes only. An approved application that fails enablement the same way on every attempt doesn't add entries, so use [enablement](/developers/api-reference/applications/get-application-enablement-progress) to follow that progress.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Applications.GetApplicationHistory(
    context.TODO(),
    "3f3caa7b-bdfe-4bf1-814b-30d54859247c",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestsReference:** `string` — The application reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.GetApplicationEnablement(RequestsReference) -> *payabli.EnablementEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the progress of setting up an approved application's services with their processors. An application's status stays `approved` or `autoapproved` while this runs, and it moves to `activated` after every requested service is set up. Use this endpoint to see why an approved merchant isn't live yet.

Enablement doesn't send webhooks, so poll this endpoint to follow it. Until enablement starts, `state` and the other progress fields are `null`, and `services` is empty. That includes applications that are in `draft`, withdrawn, or in `error`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Applications.GetApplicationEnablement(
    context.TODO(),
    "3f3caa7b-bdfe-4bf1-814b-30d54859247c",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestsReference:** `string` — The application reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.ListApplicationDocumentRequirements(RequestsReference) -> *payabli.DocumentRequirementListEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the documents an application asks for, from its template and from Payabli business rules. For example, a business with an annual revenue of $1,000,000 or more needs bank statements. Each requirement gives the `fieldPath` and `subject` to send when you upload, the formats it accepts, how many documents it takes, and how many are uploaded so far.

A person requirement appears once for each owner of the business, with that owner's `personReference`. The list is empty when the application asks for no documents.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Applications.ListApplicationDocumentRequirements(
    context.TODO(),
    "3f3caa7b-bdfe-4bf1-814b-30d54859247c",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestsReference:** `string` — The application reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.ListApplicationDocuments(RequestsReference) -> *payabli.ApplicationDocumentListEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the documents uploaded to an application. The list is empty when none are uploaded.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Applications.ListApplicationDocuments(
    context.TODO(),
    "3f3caa7b-bdfe-4bf1-814b-30d54859247c",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestsReference:** `string` — The application reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.UploadApplicationDocument(RequestsReference, request) -> *payabli.ApplicationDocumentEnvelope</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Uploads one document to an application as multipart form data. [List the application's document requirements](/developers/api-reference/applications/list-application-document-requirements) first. Send the requirement's `fieldPath`, one of its `subjectTypes` as `subject`, and, for a person requirement, its `personReference`.

The file can be up to 10 MB, in a format the requirement accepts. Payabli checks the file's content, not only its name. Each requirement takes up to `maxUploads` documents.

Uploading doesn't change the application's status. When underwriting requests documents, upload them, then call [provide documents](/developers/api-reference/applications/provide-application-documents) to return the application to review.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UploadApplicationDocumentRequest{
    File: strings.NewReader(
        "",
    ),
    FieldPath: "documents.bankStatement",
    Subject: payabli.DocumentSubjectTypeBusiness,
}
client.Applications.UploadApplicationDocument(
    context.TODO(),
    "3f3caa7b-bdfe-4bf1-814b-30d54859247c",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestsReference:** `string` — The application reference.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Applications.DeleteApplicationDocument(RequestsReference, DocumentReference) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes a document you uploaded from an application. Deleting doesn't change the application's status. A deleted document no longer counts toward its requirement, so you can upload a replacement. Deleting a document that's already deleted returns `404`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Applications.DeleteApplicationDocument(
    context.TODO(),
    "3f3caa7b-bdfe-4bf1-814b-30d54859247c",
    "019ff1d7-6e14-7c8b-a2f5-91d3b7e04c62",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestsReference:** `string` — The application reference.
    
</dd>
</dl>

<dl>
<dd>

**documentReference:** `string` — The document reference, from the upload response or [List application documents](/developers/api-reference/applications/list-application-documents).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Boarding
<details><summary><code>client.Boarding.AddApplication(request) -> *payabli.PayabliApiResponse00Responsedatanonobject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Use [Create an application](/developers/api-reference/applications/create-an-application) instead. One legacy call becomes several intelligent boarding calls, one for each record. See [Map legacy calls to new endpoints](/guides/pay-ops-developer-boarding-legacy-migrate#map-legacy-calls-to-new-endpoints).
</Warning>


Creates a boarding application in an organization. This endpoint requires an application API token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.AddApplicationRequest{
    ApplicationDataPayIn: &payabli.ApplicationDataPayIn{
        Services: &payabli.ApplicationDataPayInServices{
            Ach: &payabli.AchSetup{},
            Card: &payabli.CardSetup{
                AcceptAmex: payabli.Bool(
                    true,
                ),
                AcceptDiscover: payabli.Bool(
                    true,
                ),
                AcceptMastercard: payabli.Bool(
                    true,
                ),
                AcceptVisa: payabli.Bool(
                    true,
                ),
            },
        },
        AnnualRevenue: payabli.Float64(
            1000,
        ),
        AverageBillSize: payabli.String(
            "500",
        ),
        AverageMonthlyBill: payabli.String(
            "5650",
        ),
        Avgmonthly: payabli.Float64(
            1000,
        ),
        Baddress: payabli.String(
            "123 Walnut Street",
        ),
        Baddress1: payabli.String(
            "Suite 103",
        ),
        BankData: []*payabli.Bank{
            &payabli.Bank{
                AccountId: payabli.String(
                    "123-456",
                ),
                Nickname: payabli.String(
                    "Withdrawal Account",
                ),
                BankName: payabli.String(
                    "Test Bank 1",
                ),
                RoutingAccount: payabli.String(
                    "123123123",
                ),
                AccountNumber: payabli.String(
                    "123123100",
                ),
                TypeAccount: payabli.TypeAccountChecking.Ptr(),
                BankAccountHolderName: payabli.String(
                    "Gruzya Adventure Outfitters LLC",
                ),
                BankAccountHolderType: payabli.BankAccountHolderTypeBusiness.Ptr(),
                BankAccountFunction: payabli.Int(
                    1,
                ),
            },
            &payabli.Bank{
                AccountId: payabli.String(
                    "123-789",
                ),
                Nickname: payabli.String(
                    "Deposit Account",
                ),
                BankName: payabli.String(
                    "Test Bank 2",
                ),
                RoutingAccount: payabli.String(
                    "321321321",
                ),
                AccountNumber: payabli.String(
                    "123123200",
                ),
                TypeAccount: payabli.TypeAccountChecking.Ptr(),
                BankAccountHolderName: payabli.String(
                    "Gruzya Adventure Outfitters LLC",
                ),
                BankAccountHolderType: payabli.BankAccountHolderTypeBusiness.Ptr(),
                BankAccountFunction: payabli.Int(
                    0,
                ),
            },
        },
        Bcity: payabli.String(
            "New Vegas",
        ),
        Bcountry: payabli.String(
            "US",
        ),
        Binperson: payabli.Int(
            60,
        ),
        Binphone: payabli.Int(
            20,
        ),
        Binweb: payabli.Int(
            20,
        ),
        Bstate: payabli.String(
            "FL",
        ),
        Bsummary: payabli.String(
            "Brick and mortar store that sells office supplies",
        ),
        Btype: payabli.OwnTypeLimitedLiabilityCompany.Ptr(),
        Bzip: payabli.String(
            "33000",
        ),
        Contacts: []payabli.ApplicationDataPayInContactsItem{
            &payabli.Contacts{
                ContactEmail: payabli.String(
                    "herman@hermanscoatings.com",
                ),
                ContactName: payabli.String(
                    "Herman Martinez",
                ),
                ContactPhone: payabli.String(
                    "3055550000",
                ),
                ContactTitle: payabli.String(
                    "Owner",
                ),
            },
        },
        CreditLimit: payabli.String(
            "creditLimit",
        ),
        DbaName: payabli.String(
            "Sunshine Gutters",
        ),
        Ein: payabli.String(
            "123456789",
        ),
        Faxnumber: payabli.String(
            "1234567890",
        ),
        Highticketamt: payabli.Float64(
            1000,
        ),
        LegalName: payabli.String(
            "Sunshine Services, LLC",
        ),
        License: payabli.String(
            "2222222FFG",
        ),
        Licstate: payabli.String(
            "CA",
        ),
        Maddress: payabli.String(
            "123 Walnut Street",
        ),
        Maddress1: payabli.String(
            "STE 900",
        ),
        Mcc: payabli.String(
            "7777",
        ),
        Mcity: payabli.String(
            "Johnson City",
        ),
        Mcountry: payabli.String(
            "US",
        ),
        Mstate: payabli.String(
            "TN",
        ),
        Mzip: payabli.String(
            "37615",
        ),
        OrgId: payabli.Int64(
            int64(900123),
        ),
        Ownership: []payabli.ApplicationDataPayInOwnershipItem{
            &payabli.Owners{
                Ownername: payabli.String(
                    "John Smith",
                ),
                Ownertitle: payabli.String(
                    "CEO",
                ),
                Ownerpercent: payabli.Int(
                    100,
                ),
                Ownerssn: payabli.String(
                    "123456789",
                ),
                Ownerdob: payabli.String(
                    "01/01/1990",
                ),
                Ownerphone1: payabli.String(
                    "555888111",
                ),
                Ownerphone2: payabli.String(
                    "555888111",
                ),
                Owneremail: payabli.String(
                    "test@email.com",
                ),
                Ownerdriver: payabli.String(
                    "CA6677778",
                ),
                Oaddress: payabli.String(
                    "33 North St",
                ),
                Ocity: payabli.String(
                    "Any City",
                ),
                Ocountry: payabli.String(
                    "US",
                ),
                Odriverstate: payabli.String(
                    "CA",
                ),
                Ostate: payabli.String(
                    "CA",
                ),
                Ozip: payabli.String(
                    "55555",
                ),
            },
        },
        Phonenumber: "1234567890",
        ProcessingRegion: "US",
        RecipientEmail: payabli.String(
            "josephray@example.com",
        ),
        RecipientEmailNotification: payabli.Bool(
            true,
        ),
        Resumable: payabli.Bool(
            true,
        ),
        Signer: &payabli.SignerDataRequest{
            Name: payabli.String(
                "John Smith",
            ),
            Ssn: payabli.String(
                "123456789",
            ),
            Dob: payabli.String(
                "01/01/1976",
            ),
            Phone: payabli.String(
                "555888111",
            ),
            Email: payabli.String(
                "test@email.com",
            ),
            Address: payabli.String(
                "33 North St",
            ),
            Address1: payabli.String(
                "STE 900",
            ),
            City: payabli.String(
                "Bristol",
            ),
            Country: payabli.String(
                "US",
            ),
            State: payabli.String(
                "TN",
            ),
            Zip: payabli.String(
                "55555",
            ),
            SignedDocumentReference: payabli.String(
                "https://example.com/signed-document.pdf",
            ),
            PciAttestation: payabli.Bool(
                true,
            ),
            AttestationDate: payabli.String(
                "04/20/2025",
            ),
            AdditionalData: &payabli.AdditionalDataMap{
                "deviceId": "499585-389fj484-3jcj8hj3",
                "session": "fifji4-fiu443-fn4843",
                "timeWithCompany": "6 Years",
            },
            SignDate: payabli.String(
                "04/20/2025",
            ),
        },
        Startdate: payabli.String(
            "01/01/1990",
        ),
        TaxFillName: payabli.String(
            "Sunshine LLC",
        ),
        TemplateId: payabli.Int64(
            int64(900022),
        ),
        Ticketamt: payabli.Float64(
            1000,
        ),
        Website: payabli.String(
            "www.example.com",
        ),
        WhenCharged: payabli.WhenchargedWhenServiceProvided,
        WhenDelivered: payabli.WhendeliveredOver30Days,
        WhenProvided: payabli.WhenprovidedThirtyDaysOrLess,
        WhenRefunded: payabli.WhenrefundedThirtyDaysOrLess,
    },
}
client.Boarding.AddApplication(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*payabli.AddApplicationRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Boarding.UpdateApplication(AppId, request) -> *payabli.PayabliApiResponse00Responsedatanonobject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Update the record that holds the data instead, such as [the business](/developers/api-reference/businesses/update-a-business) or [a person](/developers/api-reference/people/update-a-person). Use [Update an application](/developers/api-reference/applications/update-an-application) only for the application's own fields.
</Warning>


Updates a boarding application by ID. This endpoint requires an application API token.


If you send `ownership`, it replaces the application's owners. Include every owner, and set `primaryOwner` again on the primary owner, or the application loses its primary owner. If you leave `ownership` out, the owners don't change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ApplicationData{}
client.Boarding.UpdateApplication(
    context.TODO(),
    352,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appId:** `int` — Boarding application ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.ApplicationData` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Boarding.DeleteApplication(AppId) -> *payabli.PayabliApiResponse00Responsedatanonobject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Use [Withdraw an application](/developers/api-reference/applications/withdraw-an-application) instead.
</Warning>


Deletes a boarding application by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Boarding.DeleteApplication(
    context.TODO(),
    352,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appId:** `int` — Boarding application ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Boarding.GetApplication(AppId) -> *payabli.ApplicationDetailsRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Use [Get an application](/developers/api-reference/applications/get-an-application) instead.
</Warning>


Retrieves the details for a boarding application by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Boarding.GetApplication(
    context.TODO(),
    352,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appId:** `int` — Boarding application ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Boarding.GetApplicationByAuth(XId, request) -> *payabli.ApplicationQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Intelligent boarding has no matching endpoint. Each application has its own hosted form link instead. See [Send merchants a boarding link](/guides/pay-ops-developer-boarding-legacy-migrate#send-merchants-a-boarding-link).
</Warning>


Gets a boarding application by authentication information. This endpoint requires an `application` API token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RequestAppByAuth{
    Email: payabli.String(
        "admin@email.com",
    ),
    ReferenceId: payabli.String(
        "129-219",
    ),
}
client.Boarding.GetApplicationByAuth(
    context.TODO(),
    "17E",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**xId:** `string` — The application ID in Hex format. Find this at the end of the boarding link URL returned in a call to api/Boarding/applink/{appId}/{mail2}. For example in:  `https://boarding-sandbox.payabli.com/boarding/externalapp/load/17E`, the xId is `17E`.
    
</dd>
</dl>

<dl>
<dd>

**email:** `*payabli.Email` — The email address the applicant used to save the application.
    
</dd>
</dl>

<dl>
<dd>

**referenceId:** `*string` — The referenceId is sent to the applicant via email when they save the application.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Boarding.GetByIdLinkApplication(BoardingLinkId) -> *payabli.BoardingLinkQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Intelligent boarding has no matching endpoint. Each application has its own hosted form link instead. See [Send merchants a boarding link](/guides/pay-ops-developer-boarding-legacy-migrate#send-merchants-a-boarding-link).
</Warning>


Retrieves details for a boarding link, by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Boarding.GetByIdLinkApplication(
    context.TODO(),
    91,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boardingLinkId:** `int` — The boarding link ID. You can find this at the end of the boarding link reference name. For example `https://boarding.payabli.com/boarding/app/myorgaccountname-00091`. The ID is `91`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Boarding.GetByTemplateIdLinkApplication(TemplateId) -> *payabli.BoardingLinkQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Intelligent boarding has no matching endpoint. Each application has its own hosted form link instead. See [Send merchants a boarding link](/guides/pay-ops-developer-boarding-legacy-migrate#send-merchants-a-boarding-link).
</Warning>


Get details for a boarding link using the boarding template ID. This endpoint requires an application API token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Boarding.GetByTemplateIdLinkApplication(
    context.TODO(),
    900022,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**templateId:** `float64` — The boarding template ID. You can find this at the end of the boarding template URL in the Payabli Portal. Example: `https://partner-sandbox.payabli.com/myorganization/boarding/edittemplate/80`. Here, the template ID is `80`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Boarding.GetExternalApplication(AppId, Mail2) -> *payabli.PayabliApiResponse00</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Intelligent boarding has no matching endpoint. Each application has its own hosted form link instead. See [Send merchants a boarding link](/guides/pay-ops-developer-boarding-legacy-migrate#send-merchants-a-boarding-link).
</Warning>


Retrieves a link and the verification code used to log into an existing boarding application. You can also use this endpoint to send a link and referenceId for an existing boarding application to an email address. The recipient can use the referenceId and email address to access and edit the application.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.GetExternalApplicationRequest{}
client.Boarding.GetExternalApplication(
    context.TODO(),
    352,
    "mail2",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**appId:** `int` — Boarding application ID.
    
</dd>
</dl>

<dl>
<dd>

**mail2:** `string` — Email address used to access the application. If `sendEmail` parameter is true, a link to the application is sent to this email address.
    
</dd>
</dl>

<dl>
<dd>

**sendEmail:** `*bool` — If `true`, sends an email that includes the link to the application to the `mail2` address. Defaults to `false`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Boarding.GetLinkApplication(BoardingLinkReference) -> *payabli.BoardingLinkQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Intelligent boarding has no matching endpoint. Each application has its own hosted form link instead. See [Send merchants a boarding link](/guides/pay-ops-developer-boarding-legacy-migrate#send-merchants-a-boarding-link).
</Warning>


Retrieves the details for a boarding link, by reference name. This endpoint requires an application API token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Boarding.GetLinkApplication(
    context.TODO(),
    "myorgaccountname-00091",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**boardingLinkReference:** `string` — The boarding link reference name. You can find this at the end of the boarding link URL. For example `https://boarding.payabli.com/boarding/app/myorgaccountname-00091`
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Boarding.ListApplications(OrgId) -> *payabli.QueryBoardingAppsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Use [List applications](/developers/api-reference/applications/list-applications) instead.
</Warning>


Returns a list of boarding applications for an organization. Use filters to limit results. Include the `exportFormat` query parameter to return the results as a file instead of a JSON response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListApplicationsRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Boarding.ListApplications(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**exportFormat:** `*payabli.ExportFormat` — Export format for file downloads. When specified, returns data as a file instead of JSON.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

Accepted field names:
- `createdAt` (gt, ge, lt, le, eq, ne)
- `startDate` (gt, ge, lt, le, eq, ne)
- `dbaname` (ct, nct)
- `legalname` (ct, nct)
- `ein` (ct, nct)
- `address` (ct, nct)
- `city` (ct, nct)
- `state` (ct, nct)
- `phone` (ct, nct)
- `mcc` (ct, nct)
- `owntype` (ct, nct)
- `ownerName` (ct, nct)
- `contactName` (ct, nct)
- `status` (in, nin, eq,ne)
- `orgParentname` (ct, nct)
- `externalpaypointID` (ct, nct, eq, ne)
- `repCode` (ct, nct, eq, ne)
- `repName` (ct, nct, eq, ne)
- `repOffice` (ct, nct, eq, ne)
Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Boarding.ListBoardingLinks(OrgId) -> *payabli.QueryBoardingLinksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Intelligent boarding has no matching endpoint. Each application has its own hosted form link instead. See [Send merchants a boarding link](/guides/pay-ops-developer-boarding-legacy-migrate#send-merchants-a-boarding-link).
</Warning>


Return a list of boarding links for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListBoardingLinksRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Boarding.ListBoardingLinks(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

Accepted field names:
- `lastUpdated` (gt, ge, lt, le, eq, ne)
- `templateName` (ct, nct)
- `referenceName` (ct, nct)
- `acceptRegister` (eq, ne)
- `acceptAuth` (eq, ne)
- `templateCode` (ct, nct)
- `templateId` (eq, ne)
- `orgParentname` (ct, nct)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: templateName(ct)=hoa return all records with template title containing "hoa"
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Boarding.AddServiceToPaypointFromApp(request) -> *payabli.CreateApplicationFromPaypointResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Use [Create an application](/developers/api-reference/applications/create-an-application) for a paypoint that's already boarded instead. See [Request more services with the API](/guides/pay-ops-developer-boarding-add-services).
</Warning>


Creates a new boarding application linked to an existing paypoint as part of the multi-product boarding flow. Use this endpoint to add new services to a paypoint without creating a duplicate record. The system copies eligible business, contact, banking, and address data from the paypoint to the new application based on 1:1 field matching. The merchant only needs to provide fields that are specific to the new service. See the [Multi-product boarding](/guides/pay-ops-developer-boarding-multi-product) guide for the full flow.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CreateApplicationFromPaypointRequest{
    PaypointId: int64(3040),
    TemplateId: int64(900022),
    RecipientEmail: "merchant@example.com",
    ReturnBoardingAccessInfoInLine: payabli.Bool(
        true,
    ),
    OnCreate: []string{
        "submitApplication",
    },
}
client.Boarding.AddServiceToPaypointFromApp(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paypointId:** `int64` — ID of the existing paypoint to link to this application.
    
</dd>
</dl>

<dl>
<dd>

**templateId:** `int64` — ID of the boarding template to use for the new application.
    
</dd>
</dl>

<dl>
<dd>

**recipientEmail:** `string` — Email address where the boarding link is sent. Required. If you don't want to email the merchant, send to an internal address and use `returnBoardingAccessInfoInLine` to retrieve the link from the response instead.
    
</dd>
</dl>

<dl>
<dd>

**returnBoardingAccessInfoInLine:** `*bool` — When `true`, returns the boarding access information directly in the response.
    
</dd>
</dl>

<dl>
<dd>

**onCreate:** `[]string` — Additional actions to trigger when the application is created. Currently only `submitApplication` is supported, which automatically submits the application on creation and skips the draft state.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Boarding.GetApplicationsByPaypointId(PaypointId) -> *payabli.QueryBoardingAppsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Use [List applications](/developers/api-reference/applications/list-applications) instead. It doesn't filter by paypoint.
</Warning>


Returns all boarding applications associated with a specific paypoint, including those created through the multi-product boarding flow. Use this endpoint to track underwriting progress across multiple service additions or to build reporting views. See the [Multi-product boarding](/guides/pay-ops-developer-boarding-multi-product) guide for the full flow.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Boarding.GetApplicationsByPaypointId(
    context.TODO(),
    int64(3040),
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paypointId:** `int64` — ID of the paypoint to retrieve applications for.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Templates
<details><summary><code>client.Templates.DeleteTemplate(TemplateId) -> *payabli.PayabliApiResponseTemplateId</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Use [Archive a template](/developers/api-reference/boarding-templates/archive-a-template) instead.
</Warning>


Deletes a template by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Templates.DeleteTemplate(
    context.TODO(),
    900022,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**templateId:** `float64` — The boarding template ID. You can find this at the end of the boarding template URL in the Payabli Portal. Example: `https://partner-sandbox.payabli.com/myorganization/boarding/edittemplate/80`. Here, the template ID is `80`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Templates.GetlinkTemplate(TemplateId, IgnoreEmpty) -> *payabli.BoardingLinkApiResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Intelligent boarding has no matching endpoint. Each application has its own hosted form link instead. See [Send merchants a boarding link](/guides/pay-ops-developer-boarding-legacy-migrate#send-merchants-a-boarding-link).
</Warning>


Generates a boarding link from a boarding template.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Templates.GetlinkTemplate(
    context.TODO(),
    900022,
    true,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**templateId:** `float64` — The boarding template ID. You can find this at the end of the boarding template URL in the Payabli Portal. Example: `https://partner-sandbox.payabli.com/myorganization/boarding/edittemplate/80`. Here, the template ID is `80`.
    
</dd>
</dl>

<dl>
<dd>

**ignoreEmpty:** `bool` — Ignore read-only and empty fields. Default is `false`. If `ignoreEmpty` = `false` and any field is empty, then the request returns a failure response. If `ignoreEmpty` = `true`, the request returns the boarding link name regardless of whether fields are empty.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Templates.GetTemplate(TemplateId) -> *payabli.TemplateQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Use [Get a template](/developers/api-reference/boarding-templates/get-a-template) instead.
</Warning>


Retrieves a boarding template's details by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Templates.GetTemplate(
    context.TODO(),
    900022,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**templateId:** `float64` — The boarding template ID. You can find this at the end of the boarding template URL in the Payabli Portal. Example: `https://partner-sandbox.payabli.com/myorganization/boarding/edittemplate/80`. Here, the template ID is `80`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Templates.ListTemplates(OrgId) -> *payabli.TemplateQueryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Use [List templates](/developers/api-reference/boarding-templates/list-templates) instead.
</Warning>


Retrieves a list of boarding templates for an organization. Use filters to limit results. You can't make a request that includes filters from the API console in the documentation. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListTemplatesRequest{
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        0,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Templates.ListTemplates(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — Max number of records to return for the query. Use `0` or negative value to return all records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>


See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `createdAt` (gt, ge, lt, le, eq, ne)
- `title` (ct, nct)
- `description` (ct, nct)
- `code` (ct, nct)
- `orgParentname` (ct, nct)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: title(ct)=hoa return all records with title containing "hoa"
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Export
<details><summary><code>client.Export.ExportApplications(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  Legacy boarding is deprecated and will be sunset in Q2 2027. Use [List applications](/developers/api-reference/applications/list-applications) instead. It doesn't export files.
</Warning>

Export a list of boarding applications for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportApplicationsRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportApplications(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `createdAt` (gt, ge, lt, le, eq, ne)
- `startDate` (gt, ge, lt, le, eq, ne)
- `dbaname`  (ct, nct)
- `legalname`  (ct, nct)
- `ein`  (ct, nct)
- `address`  (ct, nct)
- `city`  (ct, nct)
- `state`  (ct, nct)
- `phone`  (ct, nct)
- `mcc`  (ct, nct)
- `owntype`  (ct, nct)
- `ownerName`  (ct, nct)
- `contactName`  (ct, nct)
- `status`  (eq, ne)
- `orgParentname`  (ct, nct)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- `limitRecord` : max number of records for query (default="20", "0" or negative value for all)
- `fromRecord` : initial record in query

Example: `dbaname(ct)=hoa` returns all records with a `dbaname` containing "hoa"
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportBatchDetails(Format, Entry) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List batch details](/developers/api-reference/query/get-list-of-batchdetails-for-an-entrypoint) with the `exportFormat` query parameter instead.
</Warning>

Export batch details for a paypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportBatchDetailsRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportBatchDetails(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**

  - `settlementDate` (gt, ge, lt, le, eq, ne)
  - `depositDate` (gt, ge, lt, le, eq, ne): the date the funds were deposited. A released payment matches the deposit date of the batch it's funded in, not its original batch. See [Held and released payments](/guides/pay-in-batches-funding-overview#held-and-released-payments).
  - `transId`  (ne, eq, ct, nct)
  - `gatewayTransId`  (ne, eq, ct, nct)
  - `method`   (in, nin, eq, ne)
  - `settledAmount`  (gt, ge, lt, le, eq, ne)
  - `operation`    (in, nin, eq, ne)
  - `source`   (in, nin, eq, ne)
  - `batchNumber`  (ct, nct, eq, ne)
  - `payaccountLastfour`   (nct, ct)
  - `payaccountType`   (ne, eq, in, nin)
  - `customerFirstname`   (ct, nct, eq, ne)
  - `customerLastname`    (ct, nct, eq, ne)
  - `customerName`   (ct, nct)
  - `customerId`  (eq, ne)
  - `customerNumber`  (ct, nct, eq, ne)
  - `customerCompanyname`    (ct, nct, eq, ne)
  - `customerAddress` (ct, nct, eq, ne)
  - `customerCity`    (ct, nct, eq, ne)
  - `customerZip` (ct, nct, eq, ne)
  - `customerState` (ct, nct, eq, ne)
  - `customerCountry` (ct, nct, eq, ne)
  - `customerPhone` (ct, nct, eq, ne)
  - `customerEmail` (ct, nct, eq, ne)
  - `customerShippingAddress` (ct, nct, eq, ne)
  - `customerShippingCity`    (ct, nct, eq, ne)
  - `customerShippingZip` (ct, nct, eq, ne)
  - `customerShippingState` (ct, nct, eq, ne)
  - `customerShippingCountry` (ct, nct, eq, ne)
  - `orgId`  (eq) *mandatory when entry=org*
  - `isHold` (eq, ne)
  - `paypointId`  (ne, eq)
  - `paypointLegal`  (ne, eq, ct, nct)
  - `paypointDba`  (ne, eq, ct, nct)
  - `orgName`  (ne, eq, ct, nct)
  - `batchId` (ct, nct, eq, neq)
  - `additional-xxx`  (ne, eq, ct, nct) where xxx is the additional field name

Accepted parameters:
- limitRecord: max number of records for query (default="20", "0" or negative value for all)
- fromRecord: initial record in query

Example: `amount(gt)=20` return all records with amount greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportBatchDetailsOrg(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List batch details for org](/developers/api-reference/query/get-list-of-batchdetails-for-an-organization) with the `exportFormat` query parameter instead.
</Warning>

Export batch details for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportBatchDetailsOrgRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportBatchDetailsOrg(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**

  - `settlementDate` (gt, ge, lt, le, eq, ne)
  - `depositDate` (gt, ge, lt, le, eq, ne): the date the funds were deposited. A released payment matches the deposit date of the batch it's funded in, not its original batch. See [Held and released payments](/guides/pay-in-batches-funding-overview#held-and-released-payments).
  - `transId`  (ne, eq, ct, nct)
  - `gatewayTransId`  (ne, eq, ct, nct)
  - `method`   (in, nin, eq, ne)
  - `settledAmount`  (gt, ge, lt, le, eq, ne)
  - `operation`    (in, nin, eq, ne)
  - `source`   (in, nin, eq, ne)
  - `batchNumber`  (ct, nct, eq, ne)
  - `payaccountLastfour`   (nct, ct)
  - `payaccountType`   (ne, eq, in, nin)
  - `customerFirstname`   (ct, nct, eq, ne)
  - `customerLastname`    (ct, nct, eq, ne)
  - `customerName`   (ct, nct)
  - `customerId`  (eq, ne)
  - `customerNumber`  (ct, nct, eq, ne)
  - `customerCompanyname`    (ct, nct, eq, ne)
  - `customerAddress` (ct, nct, eq, ne)
  - `customerCity`    (ct, nct, eq, ne)
  - `customerZip` (ct, nct, eq, ne)
  - `customerState` (ct, nct, eq, ne)
  - `customerCountry` (ct, nct, eq, ne)
  - `customerPhone` (ct, nct, eq, ne)
  - `customerEmail` (ct, nct, eq, ne)
  - `customerShippingAddress` (ct, nct, eq, ne)
  - `customerShippingCity`    (ct, nct, eq, ne)
  - `customerShippingZip` (ct, nct, eq, ne)
  - `customerShippingState` (ct, nct, eq, ne)
  - `customerShippingCountry` (ct, nct, eq, ne)
  - `orgId`  (eq) *mandatory when entry=org*
  - `isHold` (eq, ne)
  - `paypointId`  (ne, eq)
  - `paypointLegal`  (ne, eq, ct, nct)
  - `paypointDba`  (ne, eq, ct, nct)
  - `orgName`  (ne, eq, ct, nct)
  - `batchId` (ct, nct, eq, neq)
  - `additional-xxx`  (ne, eq, ct, nct) where xxx is the additional field name

Accepted parameters:
- limitRecord: max number of records for query (default="20", "0" or negative value for all)
- fromRecord: initial record in query

Example: `amount(gt)=20` return all records with amount greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportBatches(Format, Entry) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List batches for paypoint](/developers/api-reference/query/get-list-of-batches-for-an-entrypoint) with the `exportFormat` query parameter instead.
</Warning>

Export a list of batches for an entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportBatchesRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportBatches(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `batchDate` (gt, ge, lt, le, eq, ne)
- `batchNumber` (ne, eq)
- `connectorName` (ne, eq, ct, nct)
- `method` (in, nin, eq, ne)
- `batchAmount` (gt, ge, lt, le, eq, ne)
- `feeBatchAmount` (gt, ge, lt, le, eq, ne)
- `netBatchAmount` (gt, ge, lt, le, eq, ne)
- `releaseAmount` (gt, ge, lt, le, eq, ne)
- `heldAmount` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `paypointId` (ne, eq)
- `externalPaypointID` (ct, nct, eq, ne)
- `expectedDepositDate` (gt, ge, lt, le, eq, ne)
- `batchRecords` (gt, ge, lt, le, eq, ne)
- `transferId` (ne, eq)
- `transferDate` (gt, ge, lt, le, eq, ne)
- `grossAmount` (gt, ge, lt, le, eq, ne)
- `chargeBackAmount` (gt, ge, lt, le, eq, ne)
- `returnedAmount` (gt, ge, lt, le, eq, ne)
- `billingFeeAmount` (gt, ge, lt, le, eq, ne)
- `thirdPartyPaidAmount` (gt, ge, lt, le, eq, ne)
- `netFundedAmount` (gt, ge, lt, le, eq, ne)
- `adjustmentAmount` (gt, ge, lt, le, eq, ne)
- `processor` (ne, eq, ct, nct)
- `transferStatus` (ne, eq, in, nin)

Accepted parameters:
- limitRecord: max number of records for query (default="20", "0" or negative value for all)
- fromRecord: initial record in query

Example: `batchAmount(gt)=20` returns all records with a `batchAmount` greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportBatchesOrg(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List batches for org](/developers/api-reference/query/get-list-of-batches-for-an-organization) with the `exportFormat` query parameter instead.
</Warning>

Export a list of batches for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportBatchesOrgRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportBatchesOrg(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>
See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `batchDate` (gt, ge, lt, le, eq, ne)
- `batchNumber` (ne, eq)
- `connectorName` (ne, eq, ct, nct)
- `method` (in, nin, eq, ne)
- `batchAmount` (gt, ge, lt, le, eq, ne)
- `feeBatchAmount` (gt, ge, lt, le, eq, ne)
- `netBatchAmount` (gt, ge, lt, le, eq, ne)
- `releaseAmount` (gt, ge, lt, le, eq, ne)
- `heldAmount` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `paypointId` (ne, eq)
- `externalPaypointID` (ct, nct, eq, ne)
- `expectedDepositDate` (gt, ge, lt, le, eq, ne)
- `batchRecords` (gt, ge, lt, le, eq, ne)
- `transferId` (ne, eq)
- `transferDate` (gt, ge, lt, le, eq, ne)
- `grossAmount` (gt, ge, lt, le, eq, ne)
- `chargeBackAmount` (gt, ge, lt, le, eq, ne)
- `returnedAmount` (gt, ge, lt, le, eq, ne)
- `billingFeeAmount` (gt, ge, lt, le, eq, ne)
- `thirdPartyPaidAmount` (gt, ge, lt, le, eq, ne)
- `netFundedAmount` (gt, ge, lt, le, eq, ne)
- `adjustmentAmount` (gt, ge, lt, le, eq, ne)
- `processor` (ne, eq, ct, nct)
- `transferStatus` (ne, eq, in, nin)

Accepted parameters:
- `limitRecord`: max number of records for query (default="20", "0" or negative value for all)
- `fromRecord`: initial record in query
Example: `batchAmount(gt)=20` returns all records with a `batchAmount` greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportBatchesOut(Format, Entry) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List payout batches for paypoint](/developers/api-reference/query/get-list-of-moneyout-batches-for-an-entrypoint) with the `exportFormat` query parameter instead.
</Warning>

Export a list of money out batches for a paypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportBatchesOutRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportBatchesOut(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
  - `batchDate` (gt, ge, lt, le, eq, ne)
  - `batchNumber` (ne, eq)
  - `batchAmount` (gt, ge, lt, le, eq, ne)
  - `status` (in, nin, eq, ne)
  - `paypointLegal` (ne, eq, ct, nct)
  - `paypointDba` (ne, eq, ct, nct)
  - `orgName` (ne, eq, ct, nct, nin, in)
  - `paypointId` (ne, eq)
  - `externalPaypointID` (ct, nct, eq, ne)
Accepted parameters:
- limitRecord: max number of records for query (default="20", "0" or negative value for all)
- fromRecord: initial record in query

Example: `batchAmount(gt)=20` returns all records with a `batchAmount` greater than 20.00"
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportBatchesOutOrg(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List payout batches for org](/developers/api-reference/query/get-list-of-moneyout-batches-for-an-org) with the `exportFormat` query parameter instead.
</Warning>

Export a list of money out batches for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportBatchesOutOrgRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportBatchesOutOrg(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
  - `batchDate` (gt, ge, lt, le, eq, ne)
  - `batchNumber` (ne, eq)
  - `batchAmount` (gt, ge, lt, le, eq, ne)
  - `status` (in, nin, eq, ne)
  - `paypointLegal` (ne, eq, ct, nct)
  - `paypointDba` (ne, eq, ct, nct)
  - `orgName` (ne, eq, ct, nct, nin, in)
  - `paypointId` (ne, eq)
  - `externalPaypointID` (ct, nct, eq, ne)
Accepted parameters:
- limitRecord: max number of records for query (default="20", "0" or negative value for all)
- fromRecord: initial record in query

Example: `batchAmount(gt)=20` returns all records with a `batchAmount` greater than 20.00"
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportBills(Format, Entry) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List bills by paypoint](/developers/api-reference/bill/get-list-of-bills-for-entrypoint) with the `exportFormat` query parameter instead.
</Warning>

Export a list of bills for an entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportBillsRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportBills(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `status` (in, nin, eq, ne)
- `billNumber` (ct, nct, eq, ne)
- `billDate` (gt, ge, lt, le, eq, ne)
- `billDueDate` (gt, ge, lt, le, eq, ne)
- `vendorNumber` (ct, nct, eq, ne)
- `vendorName` (ct, nct, eq, ne)
- `ein` (ct, nct, eq, ne)
- `paymentMethod` (ct, nct, eq, ne)
- `paymentId` (ct, nct, eq, ne)
- `paymentgroup` (ct, nct, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: totalAmount(gt)=20  return all records with totalAmount greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportBillsOrg(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List bills by organization](/developers/api-reference/bill/get-list-of-bills-for-organization) with the `exportFormat` query parameter instead.
</Warning>

Export a list of bills for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportBillsOrgRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportBillsOrg(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `status` (in, nin, eq, ne)
- `billNumber` (ct, nct, eq, ne)
- `billDate` (gt, ge, lt, le, eq, ne)
- `billDueDate` (gt, ge, lt, le, eq, ne)
- `vendorNumber` (ct, nct, eq, ne)
- `vendorName` (ct, nct, eq, ne)
- `ein` (ct, nct, eq, ne)
- `paymentMethod` (ct, nct, eq, ne)
- `paymentId` (ct, nct, eq, ne)
- `paymentgroup` (ct, nct, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: totalAmount(gt)=20  return all records with totalAmount greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportChargebacks(Format, Entry) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List disputes by paypoint](/developers/api-reference/chargebacks/get-list-of-chargebacks-and-returned-transactions-for-an-entrypoint) with the `exportFormat` query parameter instead.
</Warning>

Export a list of chargebacks and ACH returns for an entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportChargebacksRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportChargebacks(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `chargebackDate` (gt, ge, lt, le, eq, ne)
- `transId` (ne, eq, ct, nct)
- `method` (in, nin, eq, ne)
- `netAmount` (gt, ge, lt, le, eq, ne)
- `reasonCode` (in, nin, eq, ne)
- `reason` (ct, nct, eq, ne)
- `caseNumber` (ct, nct, eq, ne)
- `status` (in, nin, eq, ne)
- `accountType` (in, nin, eq, ne)
- `payaccountLastfour` (nct, ct)
- `payaccountType` (ne, eq, in, nin)
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId` (eq) *mandatory when entry=org*
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportChargebacksOrg(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List disputes by organization](/developers/api-reference/chargebacks/get-list-of-chargebacks-and-returned-transactions-for-an-org) with the `exportFormat` query parameter instead.
</Warning>

Export a list of chargebacks and ACH returns for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportChargebacksOrgRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportChargebacksOrg(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `chargebackDate` (gt, ge, lt, le, eq, ne)
- `transId` (ne, eq, ct, nct)
- `method` (in, nin, eq, ne)
- `netAmount` (gt, ge, lt, le, eq, ne)
- `reasonCode` (in, nin, eq, ne)
- `reason` (ct, nct, eq, ne)
- `caseNumber` (ct, nct, eq, ne)
- `status` (in, nin, eq, ne)
- `accountType` (in, nin, eq, ne)
- `payaccountLastfour` (nct, ct)
- `payaccountType` (ne, eq, in, nin)
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId` (eq) *mandatory when entry=org*
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportCustomers(Format, Entry) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List customers by paypoint](/developers/api-reference/customer/get-list-of-customers-for-an-entrypoint) with the `exportFormat` query parameter instead.
</Warning>

Export a list of customers for an entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportCustomersRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportCustomers(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `createdDate` (gt, ge, lt, le, eq, ne)
- `customernumber` (ne, eq, ct, nct)
- `firstname` (ne, eq, ct, nct)
- `lastname` (ne, eq, ct, nct)
- `name` (ct, nct)
- `address` (ne, eq, ct, nct)
- `city` (ne, eq, ct, nct)
- `country` (ne, eq, ct, nct)
- `zip` (ne, eq, ct, nct)
- `state` (ne, eq, ct, nct)
- `shippingaddress` (ne, eq, ct, nct)
- `shippingcity` (ne, eq, ct, nct)
- `shippingcountry` (ne, eq, ct, nct)
- `shippingzip` (ne, eq, ct, nct)
- `shippingstate` (ne, eq, ct, nct)
- `phone` (ne, eq, ct, nct)
- `email` (ne, eq, ct, nct)
- `company` (ne, eq, ct, nct)
- `username` (ne, eq, ct, nct)
- `balance` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name
- `orgId` (eq) *mandatory when entry=org*
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)

**Accepted comparison operators - enclosed between parentheses:**
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

**Accepted parameters:**
- limitRecord: max number of records for query (default="20", "0" or negative value for all)
- fromRecord: initial record in query

**Example:**
balance(gt)=20 return all records with balance greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportCustomersOrg(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List customers by organization](/developers/api-reference/customer/get-list-of-customers-for-an-organization) with the `exportFormat` query parameter instead.
</Warning>

Exports a list of customers for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportCustomersOrgRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportCustomersOrg(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `createdDate` (gt, ge, lt, le, eq, ne)
- `customernumber` (ne, eq, ct, nct)
- `firstname` (ne, eq, ct, nct)
- `lastname` (ne, eq, ct, nct)
- `name` (ct, nct)
- `address` (ne, eq, ct, nct)
- `city` (ne, eq, ct, nct)
- `country` (ne, eq, ct, nct)
- `zip` (ne, eq, ct, nct)
- `state` (ne, eq, ct, nct)
- `shippingaddress` (ne, eq, ct, nct)
- `shippingcity` (ne, eq, ct, nct)
- `shippingcountry` (ne, eq, ct, nct)
- `shippingzip` (ne, eq, ct, nct)
- `shippingstate` (ne, eq, ct, nct)
- `phone` (ne, eq, ct, nct)
- `email` (ne, eq, ct, nct)
- `company` (ne, eq, ct, nct)
- `username` (ne, eq, ct, nct)
- `balance` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name
- `orgId` (eq) *mandatory when entry=org*
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)

**Accepted comparison operators - enclosed between parentheses:**
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

**Accepted parameters:**
- limitRecord: max number of records for query (default="20", "0" or negative value for all)
- fromRecord: initial record in query

**Example:**
balance(gt)=20 return all records with balance greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportInvoices(Format, Entry) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List invoices by paypoint](/developers/api-reference/invoice/get-list-of-invoices-for-an-entrypoint) with the `exportFormat` query parameter instead.
</Warning>

Export list of invoices for an entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportInvoicesRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportInvoices(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
 - `invoiceDate` (gt, ge, lt, le, eq, ne)
 - `dueDate` (gt, ge, lt, le, eq, ne)
 - `sentDate` (gt, ge, lt, le, eq, ne)
 - `frequency`  (in, nin,ne, eq)
 - `invoiceType`   (eq, ne)
 - `payTerms`   (in, nin, eq, ne)
 - `paypointId`  (ne, eq)
 - `totalAmount`  (gt, ge, lt, le, eq, ne)
 - `paidAmount`  (gt, ge, lt, le, eq, ne)
 - `status`   (in, nin, eq, ne)
 - `invoiceNumber`   (ct, nct, eq, ne)
 - `purchaseOrder`   (ct, nct, eq, ne)
 - `itemProductCode` (ct, nct)
 - `itemDescription` (ct, nct)
 - `customerFirstname`   (ct, nct, eq, ne)
 - `customerLastname`    (ct, nct, eq, ne)
 - `customerName`   (ct, nct)
 - `customerId`  (eq, ne)
 - `customerNumber`  (ct, nct, eq, ne)
 - `customerCompanyname`    (ct, nct, eq, ne)
 - `customerAddress` (ct, nct, eq, ne)
 - `customerCity`    (ct, nct, eq, ne)
 - `customerZip` (ct, nct, eq, ne)
 - `customerState` (ct, nct, eq, ne)
 - `customerCountry` (ct, nct, eq, ne)
 - `customerPhone` (ct, nct, eq, ne)
 - `customerEmail` (ct, nct, eq, ne)
 - `customerShippingAddress` (ct, nct, eq, ne)
 - `customerShippingCity` (ct, nct, eq, ne)
 - `customerShippingZip` (ct, nct, eq, ne)
 - `customerShippingState` (ct, nct, eq, ne)
 - `customerShippingCountry` (ct, nct, eq, ne)
 - `orgId`  (eq)
 - `paylinkId`  (ne, eq)
 - `paypointLegal`  (ne, eq, ct, nct)
 - `paypointDba`  (ne, eq, ct, nct)
 - `orgName`  (ne, eq, ct, nct)
 - `additional-xxx`  (ne, eq, ct, nct) where xxx is the additional field name

Accepted comparison operators - enclosed between parentheses:
 - eq or empty => equal
 - gt => greater than
 - ge => greater or equal
 - lt => less than
 - le => less or equal
 - ne => not equal
 - ct => contains
 - nct => not contains
 - in => inside array
 - nin => not inside array

Accepted parameters:
 - `limitRecord` : max number of records for query (default="20", "0" or negative value for all)
 - `fromRecord` : initial record in query

Example: `totalAmount(gt)=20` returns all records with `totalAmount` greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportInvoicesOrg(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List invoices by organization](/developers/api-reference/invoice/get-list-of-invoices-for-an-organization) with the `exportFormat` query parameter instead.
</Warning>

Export a list of invoices for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportInvoicesOrgRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportInvoicesOrg(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
 - `invoiceDate` (gt, ge, lt, le, eq, ne)
 - `dueDate` (gt, ge, lt, le, eq, ne)
 - `sentDate` (gt, ge, lt, le, eq, ne)
 - `frequency` (in, nin,ne, eq)
 - `invoiceType` (eq, ne)
 - `payTerms` (in, nin, eq, ne)
 - `paypointId` (ne, eq)
 - `totalAmount` (gt, ge, lt, le, eq, ne)
 - `paidAmount` (gt, ge, lt, le, eq, ne)
 - `status` (in, nin, eq, ne)
 - `invoiceNumber` (ct, nct, eq, ne)
 - `purchaseOrder` (ct, nct, eq, ne)
 - `itemProductCode` (ct, nct)
 - `itemDescription` (ct, nct)
 - `customerFirstname` (ct, nct, eq, ne)
 - `customerLastname` (ct, nct, eq, ne)
 - `customerName` (ct, nct)
 - `customerId` (eq, ne)
 - `customerNumber` (ct, nct, eq, ne)
 - `customerCompanyname` (ct, nct, eq, ne)
 - `customerAddress` (ct, nct, eq, ne)
 - `customerCity` (ct, nct, eq, ne)
 - `customerZip` (ct, nct, eq, ne)
 - `customerState` (ct, nct, eq, ne)
 - `customerCountry` (ct, nct, eq, ne)
 - `customerPhone` (ct, nct, eq, ne)
 - `customerEmail` (ct, nct, eq, ne)
 - `customerShippingAddress` (ct, nct, eq, ne)
 - `customerShippingCity` (ct, nct, eq, ne)
 - `customerShippingZip` (ct, nct, eq, ne)
 - `customerShippingState` (ct, nct, eq, ne)
 - `customerShippingCountry` (ct, nct, eq, ne)
 - `orgId` (eq)
 - `paylinkId` (ne, eq)
 - `paypointLegal` (ne, eq, ct, nct)
 - `paypointDba` (ne, eq, ct, nct)
 - `orgName` (ne, eq, ct, nct)
 - `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name

Accepted comparison operators - enclosed between parentheses:
 - eq or empty => equal
 - gt => greater than
 - ge => greater or equal
 - lt => less than
 - le => less or equal
 - ne => not equal
 - ct => contains
 - nct => not contains
 - in => inside array
 - nin => not inside array

Accepted parameters:
 - limitRecord : max number of records for query (default="20", "0" or negative value for all)
 - fromRecord : initial record in query

Example: totalAmount(gt)=20  return all records with totalAmount greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportOrganizations(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List suborganizations by organization](/developers/api-reference/organization/get-list-of-organizations-for-entrypoint) with the `exportFormat` query parameter instead.
</Warning>

Export a list of child organizations (suborganizations) for a parent organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportOrganizationsRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportOrganizations(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `name` (ct, nct, eq, ne)
- `type` (ne, eq)
- `contactName` (ct, nct, eq, ne)
- `contactTitle` (ct, nct, eq, ne)
- `contactEmail` (ct, nct, eq, ne)
- `contactPhone` (ct, nct, eq, ne)
- `city` (ct, nct, eq, ne)
- `state` (in, nin, eq, ne)
- `address` (ct, nct, eq, ne)
- `country` (ct, nct, eq, ne)
- `zip` (ct, nct, eq, ne)
- `hasBilling` any value greater than zero is taken as TRUE otherwise is FALSE
- `hasResidual` any value greater than zero is taken as TRUE otherwise is FALSE

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: name(ct)=hoa  return all records where name contains "hoa"
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportPayout(Format, Entry) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List payouts by paypoint](/developers/api-reference/query/get-list-of-payouts-for-entrypoint) with the `exportFormat` query parameter instead.
</Warning>

Export a list of payouts and their statuses for an entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportPayoutRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportPayout(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `status` (in, nin, eq, ne)
- `transactionDate` (gt, ge, lt, le, eq, ne)
- `billNumber` (ct, nct)
- `vendorNumber` (ct, nct, eq, ne)
- `vendorName` (ct, nct, eq, ne)
- `paymentMethod` (ct, nct, eq, ne)
- `paymentId` (ct, nct, eq, ne)
- `paymentgroup` (ct, nct, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

Accepted parameters:
- limitRecord: max number of records for query (default="20", "0" or negative value for all)
- fromRecord: initial record in query

Example: totalAmount(gt)=20 return all records with totalAmount greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportPayoutOrg(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List payouts by org](/developers/api-reference/query/get-list-of-payouts-for-organization) with the `exportFormat` query parameter instead.
</Warning>

Export a list of payouts and their details for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportPayoutOrgRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportPayoutOrg(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `status` (in, nin, eq, ne)
- `transactionDate` (gt, ge, lt, le, eq, ne)
- `billNumber` (ct, nct)
- `vendorNumber` (ct, nct, eq, ne)
- `vendorName` (ct, nct, eq, ne)
- `paymentMethod` (ct, nct, eq, ne)
- `paymentId` (ct, nct, eq, ne)
- `paymentgroup` (ct, nct, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

Accepted parameters:
- limitRecord: max number of records for query (default="20", "0" or negative value for all)
- fromRecord: initial record in query

Example: totalAmount(gt)=20 return all records with totalAmount greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportPaypoints(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List paypoints by organization](/developers/api-reference/paypoint/get-list-of-paypoints-for-an-organization) with the `exportFormat` query parameter instead.
</Warning>

Export a list of paypoints in an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportPaypointsRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportPaypoints(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `createdAt` (gt, ge, lt, le, eq, ne)
- `startDate` (gt, ge, lt, le, eq, ne)
- `dbaname` (ct, nct)
- `legalname` (ct, nct)
- `ein` (ct, nct)
- `address` (ct, nct)
- `city` (ct, nct)
- `state` (ct, nct)
- `phone` (ct, nct)
- `mcc` (ct, nct)
- `owntype` (ct, nct)
- `ownerName` (ct, nct)
- `contactName` (ct, nct)
- `orgParentname` (ct, nct)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: `dbaname(ct)=hoa` returns all records with `dbaname` containing "hoa"
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportSettlements(Format, Entry) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List settled transactions for paypoint](/developers/api-reference/query/get-list-of-settled-transactions-for-an-entrypoint) with the `exportFormat` query parameter instead.
</Warning>

Export a list of settled transactions for an entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportSettlementsRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportSettlements(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `settlementDate` (gt, ge, lt, le, eq, ne)
- `transId` (ne, eq, ct, nct)
- `gatewayTransId` (ne, eq, ct, nct)
- `method` (in, nin, eq, ne)
- `settledAmount` (gt, ge, lt, le, eq, ne)
- `operation` (in, nin, eq, ne)
- `source` (in, nin, eq, ne)
- `batchNumber` (ct, nct, eq, ne)
- `payaccountLastfour` (nct, ct)
- `payaccountType` (ne, eq, in, nin)
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId` (eq) *mandatory when entry=org*
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

Accepted parameters:
- limitRecord: max number of records for query (default="20", "0" or negative value for all)
- fromRecord: initial record in query

Example: `settledAmount(gt)=20` returns all records with a `settledAmount` greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportSettlementsOrg(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List settled transactions for org](/developers/api-reference/query/get-list-of-settled-transactions-for-an-org) with the `exportFormat` query parameter instead.
</Warning>

Export a list of settled transactions for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportSettlementsOrgRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportSettlementsOrg(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `settlementDate` (gt, ge, lt, le, eq, ne)
- `transId` (ne, eq, ct, nct)
- `gatewayTransId` (ne, eq, ct, nct)
- `method` (in, nin, eq, ne)
- `settledAmount` (gt, ge, lt, le, eq, ne)
- `operation` (in, nin, eq, ne)
- `source` (in, nin, eq, ne)
- `batchNumber` (ct, nct, eq, ne)
- `payaccountLastfour` (nct, ct)
- `payaccountType` (ne, eq, in, nin)
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId` (eq) *mandatory when entry=org*
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

Accepted parameters:
- limitRecord: max number of records for query (default="20", "0" or negative value for all)
- fromRecord: initial record in query

Example: `settledAmount(gt)=20` returns all records with a `settledAmount` greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportSubscriptions(Format, Entry) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List subscriptions by paypoint](/developers/api-reference/subscription/get-list-of-subscriptions-for-an-entrypoint) with the `exportFormat` query parameter instead.
</Warning>

Export a list of subscriptions for an entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportSubscriptionsRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportSubscriptions(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `startDate` (gt, ge, lt, le, eq, ne)
- `endDate` (gt, ge, lt, le, eq, ne)
- `nextDate` (gt, ge, lt, le, eq, ne)
- `frequency` (in, nin, ne, eq)
- `method` (in, nin, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `netAmount` (gt, ge, lt, le, eq, ne)
- `feeAmount` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `untilcancelled` (eq, ne)
- `payaccountLastfour` (nct, ct)
- `payaccountType` (ne, eq, in, nin)
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId` (eq)
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportSubscriptionsOrg(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List subscriptions by organization](/developers/api-reference/subscription/get-list-of-subscriptions-for-an-org) with the `exportFormat` query parameter instead.
</Warning>

Export a list of subscriptions for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportSubscriptionsOrgRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportSubscriptionsOrg(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `startDate` (gt, ge, lt, le, eq, ne)
- `endDate` (gt, ge, lt, le, eq, ne)
- `nextDate` (gt, ge, lt, le, eq, ne)
- `frequency` (in, nin, ne, eq)
- `method` (in, nin, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `netAmount` (gt, ge, lt, le, eq, ne)
- `feeAmount` (gt, ge, lt, le, eq, ne)
- `status` (in, nin, eq, ne)
- `untilcancelled` (eq, ne)
- `payaccountLastfour` (nct, ct)
- `payaccountType` (ne, eq, in, nin)
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `orgId` (eq)
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportTransactions(Format, Entry) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List transactions for paypoint](/developers/api-reference/query/get-list-of-transactions-for-an-entrypoint) with the `exportFormat` query parameter instead.
</Warning>

Export a list of transactions for an entrypoint in a file in XLSX or CSV format. Use filters to limit results. If you don't specify a date range in the request, the last two months of data are returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportTransactionsRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportTransactions(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `transactionDate` (gt, ge, lt, le, eq, ne)
- `transId` (ne, eq, ct, nct)
- `gatewayTransId` (ne, eq, ct, nct)
- `orderId` (ne, eq)
- `idTrans` (ne, eq)
- `orgId` (ne, eq)
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `method` (in, nin, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `netAmount` (gt, ge, lt, le, eq, ne)
- `feeAmount` (gt, ge, lt, le, eq, ne)
- `operation` (in, nin, eq, ne)
- `source` (in, nin, eq, ne)
- `status` (in, nin, eq, ne)
- `settlementStatus` (in, nin, eq, ne)
- `batchNumber` (nct, ct)
- `payaccountLastfour` (nct, ct)
- `payaccountType` (ne, eq, in, nin)
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportTransactionsOrg(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List transactions for org](/developers/api-reference/query/get-list-of-transactions-for-an-organization) with the `exportFormat` query parameter instead.
</Warning>

Export a list of transactions for an org in a file in XLSX or CSV format. Use filters to limit results. If you don't specify a date range in the request, the last two months of data are returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportTransactionsOrgRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportTransactionsOrg(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `transactionDate` (gt, ge, lt, le, eq, ne)
- `transId` (ne, eq, ct, nct)
- `gatewayTransId` (ne, eq, ct, nct)
- `orderId` (ne, eq)
- `idTrans` (ne, eq)
- `orgId` (ne, eq)
- `paypointId` (ne, eq)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)
- `method` (in, nin, eq, ne)
- `totalAmount` (gt, ge, lt, le, eq, ne)
- `netAmount` (gt, ge, lt, le, eq, ne)
- `feeAmount` (gt, ge, lt, le, eq, ne)
- `operation` (in, nin, eq, ne)
- `source` (in, nin, eq, ne)
- `status` (in, nin, eq, ne)
- `settlementStatus` (in, nin, eq, ne)
- `batchNumber` (nct, ct)
- `payaccountLastfour` (nct, ct)
- `payaccountType` (ne, eq, in, nin)
- `customerFirstname` (ct, nct, eq, ne)
- `customerLastname` (ct, nct, eq, ne)
- `customerName` (ct, nct)
- `customerId` (eq, ne)
- `customerNumber` (ct, nct, eq, ne)
- `customerCompanyname` (ct, nct, eq, ne)
- `customerAddress` (ct, nct, eq, ne)
- `customerCity` (ct, nct, eq, ne)
- `customerZip` (ct, nct, eq, ne)
- `customerState` (ct, nct, eq, ne)
- `customerCountry` (ct, nct, eq, ne)
- `customerPhone` (ct, nct, eq, ne)
- `customerEmail` (ct, nct, eq, ne)
- `customerShippingAddress` (ct, nct, eq, ne)
- `customerShippingCity` (ct, nct, eq, ne)
- `customerShippingZip` (ct, nct, eq, ne)
- `customerShippingState` (ct, nct, eq, ne)
- `customerShippingCountry` (ct, nct, eq, ne)
- `additional-xxx` (ne, eq, ct, nct) where xxx is the additional field name

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array
- nin => not inside array

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportTransferDetails(Format, Entry, TransferId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [Get transfer details](/developers/api-reference/query/get-list-of-transfer-details) with the `exportFormat` query parameter instead.
</Warning>

Export a list of transfer details for an entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportTransferDetailsRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Export.ExportTransferDetails(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    "8cfec329267",
    int64(4521),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**transferId:** `int64` — Transfer identifier.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**

  - `grossAmount` (gt, ge, lt, le, eq, ne)

  - `chargeBackAmount` (gt, ge, lt, le, eq, ne)

  - `returnedAmount` (gt, ge, lt, le, eq, ne)

  - `billingFeeAmount` (gt, ge, lt, le, eq, ne)

  - `thirdPartyPaidAmount` (gt, ge, lt, le, eq, ne)

  - `netFundedAmount` (gt, ge, lt, le, eq, ne)

  - `adjustmentAmount` (gt, ge, lt, le, eq, ne)

  - `transactionId` (eq, ne, in, nin)

  - `category` (eq, ne, ct, nct)

  - `type` (eq, ne, in, nin)

  - `method` (eq, ne, in, nin)
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportTransfers(Entry) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List transfers](/developers/api-reference/query/get-list-of-transfers) with the `exportFormat` query parameter instead.
</Warning>

Get a list of transfers for an entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportTransfersRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
    SortBy: payabli.String(
        "desc(field_name)",
    ),
}
client.Export.ExportTransfers(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
  - `transferDate` (gt, ge, lt, le, eq, ne)

  - `grossAmount` (gt, ge, lt, le, eq, ne)

  - `chargeBackAmount` (gt, ge, lt, le, eq, ne)

  - `returnedAmount` (gt, ge, lt, le, eq, ne)

  - `billingFeeAmount` (gt, ge, lt, le, eq, ne)

  - `thirdPartyPaidAmount` (gt, ge, lt, le, eq, ne)

  - `netFundedAmount` (gt, ge, lt, le, eq, ne)

  - `adjustmentAmount` (gt, ge, lt, le, eq, ne)

  - `processor` (ne, eq, ct, nct)

  - `transferStatus` (ne, eq, in, nin)

  - `batchNumber` (ne, eq, ct, nct)

  - `batchId` (ne, eq, in, nin)
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — The field name to use for sorting results. Use `desc(field_name)` to sort descending by `field_name`, and use `asc(field_name)` to sort ascending by `field_name`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportVendors(Format, Entry) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List vendors by paypoint](/developers/api-reference/vendor/get-list-of-vendors-for-entrypoint) with the `exportFormat` query parameter instead.
</Warning>

Export a list of vendors for an entrypoint. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportVendorsRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportVendors(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — The paypoint's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `method` (in, nin, eq, ne)
- `enrollmentStatus` (in, nin, eq, ne)
- `status` (in, nin, eq, ne)
- `vendorNumber` (ct, nct, eq, ne)
- `name` (ct, nct, eq, ne)
- `ein` (ct, nct, eq, ne)
- `phone` (ct, nct, eq, ne)
- `email` (ct, nct, eq, ne)
- `address` (ct, nct, eq, ne)
- `city` (ct, nct, eq, ne)
- `state` (ct, nct, eq, ne)
- `country` (ct, nct, eq, ne)
- `zip` (ct, nct, eq, ne)
- `mcc` (ct, nct, eq, ne)
- `locationCode` (ct, nct, eq, ne)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Export.ExportVendorsOrg(Format, OrgId) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>
  This endpoint is deprecated. To export this data, use [List vendors by organization](/developers/api-reference/vendor/get-list-of-vendors-for-organization) with the `exportFormat` query parameter instead.
</Warning>

Export a list of vendors for an organization. Use filters to limit results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ExportVendorsOrgRequest{
    ColumnsExport: payabli.String(
        "BatchDate:Batch_Date,PaypointName:Legal_name",
    ),
    FromRecord: payabli.Int(
        251,
    ),
    LimitRecord: payabli.Int(
        1000,
    ),
}
client.Export.ExportVendorsOrg(
    context.TODO(),
    payabli.ExportFormat1Csv.Ptr(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**format:** `*payabli.ExportFormat1` — Format for the export, either XLSX or CSV.
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**columnsExport:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The number of records to skip before starting to collect the result set.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The number of records to return for the query. The maximum is 30,000 records. When this parameter isn't sent, the API returns up to 25,000 records.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `map[string]*string` 

Collection of field names, conditions, and values used to filter the query.

<Info>
  **You must remove `parameters=` from the request before you send it, otherwise Payabli will ignore the filters.**

  Because of a technical limitation, you can't make a request that includes filters from the API console on this page. The response won't be filtered. Instead, copy the request, remove `parameters=` and run the request in a different client, for example:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?parameters=totalAmount(gt)=1000&limitRecord=20

  should become:

  --url https://api-sandbox.payabli.com/api/Query/transactions/org/900123?totalAmount(gt)=1000&limitRecord=20
</Info>

See [Filters and Conditions Reference](/developers/developer-guides/pay-ops-reporting-engine-overview#filters-and-conditions-reference) for help.

**Accepted field names:**
- `method` (in, nin, eq, ne)
- `enrollmentStatus` (in, nin, eq, ne)
- `status` (in, nin, eq, ne)
- `vendorNumber` (ct, nct, eq, ne)
- `name` (ct, nct, eq, ne)
- `ein` (ct, nct, eq, ne)
- `phone` (ct, nct, eq, ne)
- `email` (ct, nct, eq, ne)
- `address` (ct, nct, eq, ne)
- `city` (ct, nct, eq, ne)
- `state` (ct, nct, eq, ne)
- `country` (ct, nct, eq, ne)
- `zip` (ct, nct, eq, ne)
- `mcc` (ct, nct, eq, ne)
- `locationCode` (ct, nct, eq, ne)
- `paypointLegal` (ne, eq, ct, nct)
- `paypointDba` (ne, eq, ct, nct)
- `orgName` (ne, eq, ct, nct)

Accepted comparison operators - enclosed between parentheses:
- eq or empty => equal
- gt => greater than
- ge => greater or equal
- lt => less than
- le => less or equal
- ne => not equal
- ct => contains
- nct => not contains
- in => inside array separated by "|"
- nin => not inside array separated by "|"

Accepted parameters:
- limitRecord : max number of records for query (default="20", "0" or negative value for all)
- fromRecord : initial record in query

Example: `netAmount(gt)=20` returns all records with a `netAmount` greater than 20.00
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization
<details><summary><code>client.Organization.AddOrganization(request) -> *payabli.AddOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an organization under a parent organization. This is also referred to as a suborganization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.AddOrganizationRequest{
    IdempotencyKey: payabli.String(
        "6B29FC40-CA47-1067-B31D-00DD010662DA",
    ),
    BillingInfo: &payabli.Instrument{
        AchAccount: "123123123",
        AchRouting: "123123123",
        BillingAddress: payabli.String(
            "123 Walnut Street",
        ),
        BillingCity: payabli.String(
            "Johnson City",
        ),
        BillingCountry: payabli.String(
            "US",
        ),
        BillingState: payabli.String(
            "TN",
        ),
        BillingZip: payabli.String(
            "37615",
        ),
    },
    Contacts: &payabli.ContactsField{
        &payabli.Contacts{
            ContactEmail: payabli.String(
                "herman@hermanscoatings.com",
            ),
            ContactName: payabli.String(
                "Herman Martinez",
            ),
            ContactPhone: payabli.String(
                "3055550000",
            ),
            ContactTitle: payabli.String(
                "Owner",
            ),
        },
    },
    HasBilling: payabli.Bool(
        true,
    ),
    HasResidual: payabli.Bool(
        true,
    ),
    OrgAddress: payabli.String(
        "123 Walnut Street",
    ),
    OrgCity: payabli.String(
        "Johnson City",
    ),
    OrgCountry: payabli.String(
        "US",
    ),
    OrgEntryName: payabli.String(
        "pilgrim-planner",
    ),
    OrgId: payabli.String(
        "900123",
    ),
    OrgLogo: &payabli.FileContent{
        FContent: payabli.String(
            "TXkgdGVzdCBmaWxlHJ==...",
        ),
        Filename: payabli.String(
            "my-doc.pdf",
        ),
        Ftype: payabli.FileContentFtypePdf.Ptr(),
        Furl: payabli.String(
            "https://mysite.com/my-doc.pdf",
        ),
    },
    OrgName: "Pilgrim Planner",
    OrgParentId: payabli.Int64(
        int64(900123),
    ),
    OrgState: payabli.String(
        "TN",
    ),
    OrgTimezone: payabli.Int(
        -5,
    ),
    OrgType: 0,
    OrgWebsite: payabli.String(
        "www.pilgrimageplanner.com",
    ),
    OrgZip: payabli.String(
        "37615",
    ),
    ReplyToEmail: "email@example.com",
}
client.Organization.AddOrganization(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**services:** `[]*payabli.ServiceCost` 
    
</dd>
</dl>

<dl>
<dd>

**billingInfo:** `*payabli.Instrument` 
    
</dd>
</dl>

<dl>
<dd>

**contacts:** `*payabli.ContactsField` 
    
</dd>
</dl>

<dl>
<dd>

**hasBilling:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**hasResidual:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**orgAddress:** `*payabli.Orgaddress` 
    
</dd>
</dl>

<dl>
<dd>

**orgCity:** `*payabli.Orgcity` 
    
</dd>
</dl>

<dl>
<dd>

**orgCountry:** `*payabli.Orgcountry` 
    
</dd>
</dl>

<dl>
<dd>

**orgEntryName:** `*payabli.Orgentryname` 
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `*payabli.Orgidstring` 
    
</dd>
</dl>

<dl>
<dd>

**orgLogo:** `*payabli.FileContent` 
    
</dd>
</dl>

<dl>
<dd>

**orgName:** `payabli.Orgname` 
    
</dd>
</dl>

<dl>
<dd>

**orgParentId:** `*payabli.OrgParentId` 
    
</dd>
</dl>

<dl>
<dd>

**orgState:** `*payabli.Orgstate` 
    
</dd>
</dl>

<dl>
<dd>

**orgTimezone:** `*payabli.Orgtimezone` 
    
</dd>
</dl>

<dl>
<dd>

**orgType:** `payabli.Orgtype` 
    
</dd>
</dl>

<dl>
<dd>

**orgWebsite:** `*payabli.Orgwebsite` 
    
</dd>
</dl>

<dl>
<dd>

**orgZip:** `*payabli.Orgzip` 
    
</dd>
</dl>

<dl>
<dd>

**replyToEmail:** `payabli.ReplyToEmail` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.EditOrganization(OrgIdPathParam, request) -> *payabli.EditOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an organization's details by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.OrganizationData{
    Contacts: &payabli.ContactsField{
        &payabli.Contacts{
            ContactEmail: payabli.String(
                "herman@hermanscoatings.com",
            ),
            ContactName: payabli.String(
                "Herman Martinez",
            ),
            ContactPhone: payabli.String(
                "3055550000",
            ),
            ContactTitle: payabli.String(
                "Owner",
            ),
        },
    },
    OrgAddress: payabli.String(
        "123 Walnut Street",
    ),
    OrgCity: payabli.String(
        "Johnson City",
    ),
    OrgCountry: payabli.String(
        "US",
    ),
    OrgEntryName: payabli.String(
        "pilgrim-planner",
    ),
    OrgId: payabli.String(
        "900123",
    ),
    OrgName: payabli.String(
        "Pilgrim Planner",
    ),
    OrgState: payabli.String(
        "TN",
    ),
    OrgTimezone: payabli.Int(
        -5,
    ),
    OrgType: payabli.Int(
        0,
    ),
    OrgWebsite: payabli.String(
        "www.pilgrimageplanner.com",
    ),
    OrgZip: payabli.String(
        "37615",
    ),
}
client.Organization.EditOrganization(
    context.TODO(),
    900123,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgIdPathParam:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>

<dl>
<dd>

**services:** `[]*payabli.ServiceCost` 
    
</dd>
</dl>

<dl>
<dd>

**billingInfo:** `*payabli.Instrument` 
    
</dd>
</dl>

<dl>
<dd>

**contacts:** `*payabli.ContactsField` 
    
</dd>
</dl>

<dl>
<dd>

**hasBilling:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**hasResidual:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**orgAddress:** `*payabli.Orgaddress` 
    
</dd>
</dl>

<dl>
<dd>

**orgCity:** `*payabli.Orgcity` 
    
</dd>
</dl>

<dl>
<dd>

**orgCountry:** `*payabli.Orgcountry` 
    
</dd>
</dl>

<dl>
<dd>

**orgEntryName:** `*payabli.Orgentryname` 
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `*payabli.Orgidstring` 
    
</dd>
</dl>

<dl>
<dd>

**orgLogo:** `*payabli.FileContent` 
    
</dd>
</dl>

<dl>
<dd>

**orgName:** `*payabli.Orgname` 
    
</dd>
</dl>

<dl>
<dd>

**orgParentId:** `*payabli.OrgParentId` 
    
</dd>
</dl>

<dl>
<dd>

**orgState:** `*payabli.Orgstate` 
    
</dd>
</dl>

<dl>
<dd>

**orgTimezone:** `*payabli.Orgtimezone` 
    
</dd>
</dl>

<dl>
<dd>

**orgType:** `*payabli.Orgtype` 
    
</dd>
</dl>

<dl>
<dd>

**orgWebsite:** `*payabli.Orgwebsite` 
    
</dd>
</dl>

<dl>
<dd>

**orgZip:** `*payabli.Orgzip` 
    
</dd>
</dl>

<dl>
<dd>

**replyToEmail:** `*payabli.ReplyToEmail` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.DeleteOrganization(OrgId) -> *payabli.DeleteOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an organization by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.DeleteOrganization(
    context.TODO(),
    900123,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.GetBasicOrganization(Entry) -> *payabli.GetBasicOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets an organization's basic information by entry name (entrypoint identifier).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.GetBasicOrganization(
    context.TODO(),
    "pilgrim-planner",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The organization's entry name (`OrgEntryName`).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.GetBasicOrganizationById(OrgId) -> *payabli.GetBasicOrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets an organization's basic details by org ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.GetBasicOrganizationById(
    context.TODO(),
    900123,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.GetOrganization(OrgId) -> *payabli.OrganizationQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves details for an organization by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.GetOrganization(
    context.TODO(),
    900123,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.GetSettingsOrganization(OrgId) -> *payabli.SettingsQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves an organization's settings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.GetSettingsOrganization(
    context.TODO(),
    900123,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int` — The numeric identifier for organization, assigned by Payabli.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Management
<details><summary><code>client.Management.VerifyAccountDetails(Entry, request) -> *payabli.VerifyAccountDetailsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Verifies a bank account and returns detailed verification results from the verification network, including bank name, account status, and response codes. Unlike a pass/fail verification, this endpoint returns granular data to support decision-making and troubleshooting.

When bank authentication is enabled for the paypoint's organization, the endpoint performs an identity verification check on the account holder. Otherwise, it performs an account existence check. When bank authentication is enabled, the `accountHolderType` and `holderName` fields are required.

Requires `inboundpayments_create` or `outboundpayments_create` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.VerifyAccountDetailsRequest{
    RoutingNumber: "122105278",
    AccountNumber: "0000000016",
    AccountType: payabli.String(
        "Checking",
    ),
    Country: payabli.String(
        "US",
    ),
    AccountHolderType: payabli.String(
        "personal",
    ),
    HolderName: payabli.String(
        "Jane Doe",
    ),
}
client.Management.VerifyAccountDetails(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — The paypoint's entry name identifier.
    
</dd>
</dl>

<dl>
<dd>

**routingNumber:** `string` — The bank routing number to verify.
    
</dd>
</dl>

<dl>
<dd>

**accountNumber:** `string` — The bank account number to verify.
    
</dd>
</dl>

<dl>
<dd>

**accountType:** `*string` — The type of bank account, such as `Checking` or `Savings`.
    
</dd>
</dl>

<dl>
<dd>

**country:** `*string` — The ISO country code for the bank account, such as `US`.
    
</dd>
</dl>

<dl>
<dd>

**accountHolderType:** `*string` — The type of account holder. Accepted values are `personal` or `business`. Required when bank authentication is enabled for the paypoint's organization.
    
</dd>
</dl>

<dl>
<dd>

**holderName:** `*string` — The name of the bank account holder. For personal accounts, provide the holder's full name (for example, `Jane Doe`); the value is split on the first space into first and last name. For business accounts, provide the legal business name. Required when bank authentication is enabled for the paypoint's organization.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Statistic
<details><summary><code>client.Statistic.BasicStats(Mode, Freq, Level, EntryId) -> []*payabli.StatBasicExtendedQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the basic statistics for an organization or a paypoint over a date range, grouped by a frequency. The response returns one row per time bucket. Counts and volumes cover approved transactions only and leave out declines. Volumes are net of fees.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.BasicStatsRequest{
    StartDate: payabli.String(
        "2025-11-01",
    ),
    EndDate: payabli.String(
        "2025-11-30",
    ),
}
client.Statistic.BasicStats(
    context.TODO(),
    "custom",
    "m",
    2,
    int64(1000000),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**mode:** `string` 

Mode for the request. Allowed values:

- `custom` - Allows you to set a custom date range
- `ytd` - Year To Date
- `mtd` - Month To Date
- `wtd` - Week To Date
- `today` - All current day
- `m12` - Last 12 months
- `d30` - Last 30 days
- `h24` - Last 24 hours
- `lasty` - Last Year
- `lastm` - Last Month
- `lastw` - Last Week
- `yesterday` - Last Day
    
</dd>
</dl>

<dl>
<dd>

**freq:** `string` 

Frequency to group series. Allowed values:

- `m` - monthly
- `w` - weekly
- `d` - daily
- `h` - hourly

For example, `w` groups the results by week.
    
</dd>
</dl>

<dl>
<dd>

**level:** `int` 

The entry level for the request:
  - 0 for Organization
  - 2 for Paypoint
    
</dd>
</dl>

<dl>
<dd>

**entryId:** `int64` — Identifier in Payabli for the entity.
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` 

Used with `custom` mode. The end date for the range.
Valid formats:
  - YYYY-mm-dd
  - YYYY/mm/dd
  - mm-dd-YYYY
  - mm/dd/YYYY
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `*string` 

Used with `custom` mode. The start date for the range.
Valid formats:
   - YYYY-mm-dd
   - YYYY/mm/dd
   -  mm-dd-YYYY
   - mm/dd/YYYY
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Statistic.CustomerBasicStats(Mode, Freq, CustomerId) -> []*payabli.StatCustomerBasicQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the basic statistics for a customer over a date range, grouped by a frequency. This is a Pay In view: it counts the customer's approved transactions and returns one row per time bucket. Volume here is the gross amount, before fees.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Statistic.CustomerBasicStats(
    context.TODO(),
    "m12",
    "m",
    4440,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**mode:** `string` 

Mode for request. Allowed values:

- `ytd` - Year To Date
- `mtd` - Month To Date
- `wtd` - Week To Date
- `today` - All current day
- `m12` - Last 12 months
- `d30` - Last 30 days
- `h24` - Last 24 hours
- `lasty` - Last Year
- `lastm` - Last Month
- `lastw` - Last Week
- `yesterday` - Last Day
    
</dd>
</dl>

<dl>
<dd>

**freq:** `string` 

Frequency to group series. Allowed values:

- `m` - monthly
- `w` - weekly
- `d` - daily
- `h` - hourly

For example, `w` groups the results by week.
    
</dd>
</dl>

<dl>
<dd>

**customerId:** `int` — Payabli-generated customer ID. Maps to "Customer ID" column in the Payabli Portal.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Statistic.SubStats(Interval, Level, EntryId) -> []*payabli.SubscriptionStatsQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves subscription statistics for a paypoint or organization, bucketed by how soon active subscriptions are due to renew. This is a forward-looking forecast of upcoming renewals, not charges already taken. Request a single window with `interval`, or `all` to return every window in one call.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Statistic.SubStats(
    context.TODO(),
    "all",
    2,
    int64(1000000),
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**interval:** `string` 

Interval to get the data. Allowed values:

- `all` - all intervals
- `30` - 1-30 days
- `60` - 31-60 days
- `90` - 61-90 days
- `plus` - +90 days
    
</dd>
</dl>

<dl>
<dd>

**level:** `int` 

The entry level for the request:
  - 0 for Organization
  - 2 for Paypoint
    
</dd>
</dl>

<dl>
<dd>

**entryId:** `int64` — Identifier in Payabli for the entity.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Statistic.VendorBasicStats(Mode, Freq, IdVendor) -> []*payabli.StatisticsVendorQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the basic statistics about a vendor over a date range, grouped by frequency. The response returns one row per time bucket, breaking the vendor's bills down by bill state (active, sent to approval, approved, in transit, paid, and so on). Volumes are net of fees.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Statistic.VendorBasicStats(
    context.TODO(),
    "ytd",
    "m",
    1,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**mode:** `string` 

Mode for request. Allowed values:

- `ytd` - Year To Date
- `mtd` - Month To Date
- `wtd` - Week To Date
- `today` - All current day
- `m12` - Last 12 months
- `d30` - Last 30 days
- `h24` - Last 24 hours
- `lasty` - Last Year
- `lastm` - Last Month
- `lastw` - Last Week
- `yesterday` - Last Day
    
</dd>
</dl>

<dl>
<dd>

**freq:** `string` 

Frequency to group series. Allowed values:

- `m` - monthly
- `w` - weekly
- `d` - daily
- `h` - hourly

For example, `w` groups the results by week.
    
</dd>
</dl>

<dl>
<dd>

**idVendor:** `int` — Vendor ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Notification
<details><summary><code>client.Notification.AddNotification(request) -> *payabli.PayabliApiResponseNotifications</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new notification or autogenerated report.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.AddNotificationRequest{
    NotificationStandardRequest: &payabli.NotificationStandardRequest{
        Content: &payabli.NotificationStandardRequestContent{
            EventType: payabli.NotificationStandardRequestContentEventTypeCreatedapplication.Ptr(),
        },
        Frequency: payabli.NotificationStandardRequestFrequencyUntilcancelled,
        Method: payabli.NotificationStandardRequestMethodWeb,
        OwnerId: payabli.Int(
            900123,
        ),
        OwnerType: 0,
        Status: payabli.Int(
            1,
        ),
        Target: "https://webhook.site/2871b8f8-edc7-441a-b376-98d8c8e33275",
    },
}
client.Notification.AddNotification(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*payabli.AddNotificationRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Notification.GetNotification(NId) -> *payabli.NotificationQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single notification or autogenerated report's details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Notification.GetNotification(
    context.TODO(),
    "1717",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nId:** `string` — Notification ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Notification.UpdateNotification(NId, request) -> *payabli.PayabliApiResponseNotifications</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a notification or autogenerated report.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UpdateNotificationRequest{
    NotificationStandardRequest: &payabli.NotificationStandardRequest{
        Content: &payabli.NotificationStandardRequestContent{
            EventType: payabli.NotificationStandardRequestContentEventTypeApprovedpayment.Ptr(),
        },
        Frequency: payabli.NotificationStandardRequestFrequencyUntilcancelled,
        Method: payabli.NotificationStandardRequestMethodEmail,
        OwnerId: payabli.Int(
            136,
        ),
        OwnerType: 0,
        Status: payabli.Int(
            1,
        ),
        Target: "newemail@email.com",
    },
}
client.Notification.UpdateNotification(
    context.TODO(),
    "1717",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nId:** `string` — Notification ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.UpdateNotificationRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Notification.DeleteNotification(NId) -> *payabli.PayabliApiResponseNotifications</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a single notification or autogenerated report.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Notification.DeleteNotification(
    context.TODO(),
    "1717",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nId:** `string` — Notification ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Notification.GetReportFile(Id) -> payabli.File</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a copy of a generated report by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Notification.GetReportFile(
    context.TODO(),
    int64(1000000),
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `int64` — Report ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## User
<details><summary><code>client.User.AddUser(request) -> *payabli.AddUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use this endpoint to add a new user to an organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UserData{}
client.User.AddUser(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `*payabli.UserData` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.GetUser(UserId) -> *payabli.UserQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use this endpoint to retrieve information about a specific user within an organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.GetUserRequest{
    Entry: payabli.String(
        "8cfec329267",
    ),
}
client.User.GetUser(
    context.TODO(),
    int64(1000000),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `int64` — The Payabli-generated `userId` value.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `*string` — The entrypoint identifier.
    
</dd>
</dl>

<dl>
<dd>

**level:** `*int` — Entry level: 0 - partner, 2 - paypoint
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.EditUser(UserId, request) -> *payabli.PayabliApiResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use this endpoint to modify the details of a specific user within an organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UserData{}
client.User.EditUser(
    context.TODO(),
    int64(1000000),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `int64` — User Identifier
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.UserData` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.DeleteUser(UserId) -> *payabli.DeleteUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use this endpoint to delete a specific user within an organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.User.DeleteUser(
    context.TODO(),
    int64(1000000),
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `int64` — The Payabli-generated `userId` value.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.AuthUser(Provider, request) -> *payabli.PayabliApiResponseMfaBasic</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint requires an application API token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UserAuthRequest{}
client.User.AuthUser(
    context.TODO(),
    "provider",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `string` — Auth provider. Pass `null` to use the built-in provider.
    
</dd>
</dl>

<dl>
<dd>

**email:** `*payabli.Email` 
    
</dd>
</dl>

<dl>
<dd>

**entry:** `*string` — Identifier for entry point originating the request (used by front-end apps)
    
</dd>
</dl>

<dl>
<dd>

**entryType:** `*int` — Type of entry identifier: 0 - partner, 2 - paypoint. This is used by front-end apps, required if an Entry is indicated.
    
</dd>
</dl>

<dl>
<dd>

**psw:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `*int64` 
    
</dd>
</dl>

<dl>
<dd>

**userTokenId:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.AuthRefreshUser() -> *payabli.PayabliApiResponseUserMfa</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use this endpoint to refresh the authentication token for a user within an organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.User.AuthRefreshUser(
    context.TODO(),
)
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.AuthResetUser(request) -> *payabli.AuthResetUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use this endpoint to initiate a password reset for a user within an organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UserAuthResetRequest{}
client.User.AuthResetUser(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**email:** `*payabli.Email` — The user's email address.
    
</dd>
</dl>

<dl>
<dd>

**entry:** `*string` — Identifier for entrypoint originating the request (used by front-end apps)
    
</dd>
</dl>

<dl>
<dd>

**entryType:** `*int` — Type of entry identifier: 0 - partner, 2 - paypoint. This is used by front-end apps, required if an Entry is indicated.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.ChangePswUser(request) -> *payabli.ChangePswUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use this endpoint to change the password for a user within an organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UserAuthPswResetRequest{}
client.User.ChangePswUser(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**psw:** `*string` — New User password
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.LogoutUser() -> *payabli.LogoutUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use this endpoint to log a user out from the system.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.User.LogoutUser(
    context.TODO(),
)
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.ValidateMfaUser(request) -> *payabli.PayabliApiResponseUserMfa</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use this endpoint to validate the multi-factor authentication (MFA) code for a user within an organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.MfaValidationData{}
client.User.ValidateMfaUser(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**mfaCode:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**mfaValidationCode:** `*payabli.MfaValidationCode` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.EditMfaUser(UserId, request) -> *payabli.EditMfaUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use this endpoint to enable or disable multi-factor authentication (MFA) for a user within an organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.MfaData{}
client.User.EditMfaUser(
    context.TODO(),
    int64(1000000),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `int64` — User Identifier
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.MfaData` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.ResendMfaCode(Usrname, Entry, EntryType) -> *payabli.PayabliApiResponseMfaBasic</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resends the MFA code to the user via the selected MFA mode (email or SMS).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.User.ResendMfaCode(
    context.TODO(),
    "usrname",
    "8cfec329267",
    1,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**usrname:** `string` — 
    
</dd>
</dl>

<dl>
<dd>

**entry:** `string` — 
    
</dd>
</dl>

<dl>
<dd>

**entryType:** `int` — 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Vendor
<details><summary><code>client.Vendor.AddVendor(Entry, request) -> *payabli.PayabliApiResponseVendors</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a vendor in an entrypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.VendorData{
    VendorNumber: payabli.String(
        "VEN-123",
    ),
    Address1: payabli.String(
        "123 Ocean Drive",
    ),
    Address2: payabli.String(
        "Suite 400",
    ),
    BillingData: &payabli.BillingData{
        AccountNumber: payabli.String(
            "123123123",
        ),
        BankAccountFunction: payabli.Int(
            0,
        ),
        BankAccountHolderName: payabli.String(
            "Gruzya Adventure Outfitters LLC",
        ),
        BankAccountHolderType: payabli.BankAccountHolderTypeBusiness.Ptr(),
        BankName: payabli.String(
            "Country Bank",
        ),
        Id: payabli.Int(
            123,
        ),
        RoutingAccount: payabli.String(
            "123123123",
        ),
        TypeAccount: payabli.TypeAccountChecking.Ptr(),
    },
    City: payabli.String(
        "Miami",
    ),
    Contacts: &payabli.ContactsField{
        &payabli.Contacts{
            ContactEmail: payabli.String(
                "example@email.com",
            ),
            ContactName: payabli.String(
                "Herman Martinez",
            ),
            ContactPhone: payabli.String(
                "3055550000",
            ),
            ContactTitle: payabli.String(
                "Owner",
            ),
        },
    },
    Country: payabli.String(
        "US",
    ),
    CustomerVendorAccount: payabli.String(
        "A-37622",
    ),
    Ein: payabli.String(
        "12-3456789",
    ),
    Email: payabli.String(
        "example@email.com",
    ),
    InternalReferenceId: payabli.Int64(
        int64(123),
    ),
    LocationCode: payabli.String(
        "MIA123",
    ),
    Mcc: payabli.String(
        "7777",
    ),
    Name1: payabli.String(
        "Herman's Coatings and Masonry",
    ),
    Name2: payabli.String(
        "HCM Services",
    ),
    PayeeName1: payabli.String(
        "Herman Martinez",
    ),
    PayeeName2: payabli.String(
        "Herman Coatings",
    ),
    PaymentMethod: payabli.String(
        "managed",
    ),
    Phone: payabli.String(
        "5555555555",
    ),
    RemitAddress1: payabli.String(
        "123 Walnut Street",
    ),
    RemitAddress2: payabli.String(
        "Suite 900",
    ),
    RemitCity: payabli.String(
        "Miami",
    ),
    RemitCountry: payabli.String(
        "US",
    ),
    RemitState: payabli.String(
        "FL",
    ),
    RemitZip: payabli.String(
        "31113",
    ),
    State: payabli.String(
        "FL",
    ),
    VendorStatus: payabli.Int(
        1,
    ),
    Issue1099: payabli.Bool(
        true,
    ),
    Zip: payabli.String(
        "33139",
    ),
}
client.Vendor.AddVendor(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — Entrypoint identifier.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.VendorData` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vendor.GetVendor(IdVendor) -> *payabli.VendorQueryRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a vendor's details, including enrichment status and payment acceptance info when available.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Vendor.GetVendor(
    context.TODO(),
    1,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idVendor:** `int` — Vendor ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vendor.EditVendor(IdVendor, request) -> *payabli.PayabliApiResponseVendors</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a vendor's information. Send only the fields you need to update.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.VendorData{
    Name1: payabli.String(
        "Theodore's Janitorial",
    ),
}
client.Vendor.EditVendor(
    context.TODO(),
    1,
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idVendor:** `int` — Vendor ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.VendorData` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vendor.DeleteVendor(IdVendor) -> *payabli.PayabliApiResponseVendors</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a vendor.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Vendor.DeleteVendor(
    context.TODO(),
    1,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idVendor:** `int` — Vendor ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vendor.EnrichVendor(Entry, request) -> *payabli.VendorEnrichResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Triggers AI-powered vendor enrichment for an existing vendor. Runs one or more enrichment stages (invoice scan, web search) based on the `scope` parameter. Can automatically apply extracted payment acceptance info and vendor contact information to the vendor record, or return raw results for manual review. Contact Payabli to enable this feature.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.VendorEnrichRequest{
    VendorId: int64(456),
    Scope: []string{
        "invoice_scan",
    },
    ApplyEnrichmentData: payabli.Bool(
        false,
    ),
    InvoiceFile: &payabli.FileContent{
        FContent: payabli.String(
            "<base64-encoded-pdf>",
        ),
        Filename: payabli.String(
            "invoice-2026-001.pdf",
        ),
        Ftype: payabli.FileContentFtypePdf.Ptr(),
    },
    FallbackMethod: payabli.String(
        "check",
    ),
}
client.Vendor.EnrichVendor(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — Entrypoint identifier.
    
</dd>
</dl>

<dl>
<dd>

**vendorId:** `int64` — ID of the vendor to enrich. Must be active and belong to the given entrypoint.
    
</dd>
</dl>

<dl>
<dd>

**scope:** `[]string` — Enrichment stages to run. Valid values are `invoice_scan` and `web_search`. Stages run in order: invoice scan first, then web search. If the vendor becomes payout-ready after invoice scan, web search is skipped.
    
</dd>
</dl>

<dl>
<dd>

**applyEnrichmentData:** `*bool` 

When `true` (the default), extracted data is automatically written to the vendor record. By default, only empty fields are populated. To replace existing values, set `overwriteExistingData` to `true`. When `false`, the vendor record isn't modified. In both cases, `enrichmentData` in the response contains the extracted results. Use `false` for UI flows where users review and confirm changes before applying them with the update vendor endpoint.

Enrichment never writes the vendor's remit fields (`remitAddress1`, `remitAddress2`, `remitCity`, `remitState`, `remitZip`, `remitCountry`, and `RemitEmail`). Use the update vendor endpoint to set them.
    
</dd>
</dl>

<dl>
<dd>

**overwriteExistingData:** `*bool` 

When `true` and `applyEnrichmentData` is `true`, enriched values replace the vendor's existing general address, phone, and email. When `false` (the default), enrichment only fills empty fields. Ignored when `applyEnrichmentData` is `false`.

When `true`:
- The address is replaced as a whole, and only when the enriched address is complete (street, city, state, and ZIP code). `Address1`, `City`, `State`, `Zip`, and `Country` are replaced together, and `Address2` is cleared. If the enriched address has no country, the existing country is cleared. An incomplete enriched address only fills empty fields.
- When `scope` includes both `invoice_scan` and `web_search`, web search doesn't overwrite a field that the invoice scan wrote in the same request. If the invoice scan wrote any address field, web search doesn't change the address.
- The requested stages run even if the vendor matches an enriched vendor in the Payabli vendor network, and they're billed like any other request. If none of the stages succeeds, the response returns the network data with `status` set to `completed_from_network`.
    
</dd>
</dl>

<dl>
<dd>

**scheduleCallIfNeeded:** `*bool` — When `true`, Payabli schedules an AI outreach call to the vendor if the enrichment stages return insufficient payment acceptance info. The call collects the vendor's preferred payment method and contact email. This is the third enrichment stage and is opt-in at the org level. See the schedule outreach call endpoint for behavior and requirements.
    
</dd>
</dl>

<dl>
<dd>

**invoiceFile:** `*payabli.FileContent` — PDF invoice file, Base64-encoded. Required when `scope` includes `invoice_scan`.
    
</dd>
</dl>

<dl>
<dd>

**billId:** `*int64` — Bill ID to associate with this enrichment request.
    
</dd>
</dl>

<dl>
<dd>

**fallbackMethod:** `*string` — Payment method to apply if enrichment can't find payment details. Values are `check`, `ach`, or `card`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vendor.ScheduleEnrichmentCall(Entry, request) -> *payabli.VendorScheduleCallResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Schedules an AI outreach call to a vendor to collect their preferred payment method and contact email. This is the third enrichment stage. Calls are scheduled for the next business day at around 9 AM in the vendor's timezone, with retries on no-answer and a fallback payment method applied when retries are exhausted. This feature is opt-in at the org level. Contact your Payabli representative to enable it, provision a phone number, and discuss pricing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ScheduleEnrichmentCallRequest{
    VendorId: int64(456),
    Phone: payabli.String(
        "5555550200",
    ),
    EnrichmentId: payabli.String(
        "enrich-3890-a1b2c3d4",
    ),
    BillId: payabli.Int64(
        int64(54323),
    ),
    FallbackMethod: payabli.String(
        "check",
    ),
    MaxRetries: payabli.Int(
        3,
    ),
    Timezone: payabli.String(
        "America/New_York",
    ),
}
client.Vendor.ScheduleEnrichmentCall(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `string` — Entrypoint identifier.
    
</dd>
</dl>

<dl>
<dd>

**vendorId:** `int64` — ID of the vendor to call. Must be active and belong to the entrypoint in the path.
    
</dd>
</dl>

<dl>
<dd>

**phone:** `*string` — Vendor phone number to call, digits only. Optional. When omitted, Payabli uses the phone number on the vendor's record. If the vendor has no phone on record, the request returns an error.
    
</dd>
</dl>

<dl>
<dd>

**enrichmentId:** `*string` — ID of the originating enrichment run to associate with this call. Optional. When omitted, Payabli generates a standalone call schedule and skips the enrichment lookup. The bill due-date check only runs when both `enrichmentId` and `billId` are supplied.
    
</dd>
</dl>

<dl>
<dd>

**billId:** `*int64` — Bill ID used for the due-date check. When the bill is due in fewer than three days, the call is skipped and the fallback method is applied. Only evaluated when `enrichmentId` is also supplied.
    
</dd>
</dl>

<dl>
<dd>

**fallbackMethod:** `*string` — Payment method to apply to the vendor record if the call can't determine a preference or all retries are exhausted. Values are `check` (the default) or `managed`.
    
</dd>
</dl>

<dl>
<dd>

**maxRetries:** `*int` — Number of times to retry the call if the vendor doesn't answer. Defaults to 3. Maximum is 5. The get outreach call status response reports this value as `maxAttempts`.
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `*string` — IANA timezone identifier used to schedule the call in the vendor's local time. Defaults to `America/New_York`.
    
</dd>
</dl>

<dl>
<dd>

**sendNow:** `*bool` — When `true`, dispatches the call immediately and bypasses the business-hours window and the bill due-date check. Defaults to `false`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vendor.GetEnrichmentCallStatus(IdVendor) -> *payabli.VendorCallStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the latest AI outreach call activity for a vendor. The response is a composite object with a `state` discriminator (`none`, `scheduled`, `successful`, or `failed`); the block that matches the current state is populated. When the vendor has no call activity, `state` is `none` and the response returns HTTP 200.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Vendor.GetEnrichmentCallStatus(
    context.TODO(),
    int64(456),
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idVendor:** `int64` — ID of the vendor to read call status for.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## GhostCard
<details><summary><code>client.GhostCard.CreateGhostCard(Entry, request) -> *payabli.CreateGhostCardResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a ghost card, a multi-use virtual debit card issued to a vendor for recurring or discretionary spend.

Unlike single-use virtual cards issued as part of a payout transaction, ghost cards aren't tied to a specific payout. They're issued directly to a vendor and can be reused up to a configurable number of times within the card's spending limits.

Only one ghost card can exist per vendor per paypoint. If the vendor already has an active or inactive card (a paused card is inactive), the request fails with error `7067`. To issue a new card to the same vendor, cancel the existing card first. Canceled and expired cards don't count toward this limit. See [Cancel ghost card](/developers/api-reference/cards/cancel-ghost-card).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CreateGhostCardRequestBody{
    VendorId: int64(456),
    ExpenseLimit: 500,
    Amount: 500,
    MaxNumberOfUses: 3,
    ExactAmount: false,
    ExpenseLimitPeriod: "monthly",
    BillingCycle: "monthly",
    BillingCycleDay: "1",
    DailyTransactionCount: 5,
    DailyAmountLimit: 200,
    TransactionAmountLimit: 100,
    Mcc: payabli.String(
        "5411",
    ),
    Tcc: payabli.String(
        "R",
    ),
    Misc1: payabli.String(
        "PO-98765",
    ),
    Misc2: payabli.String(
        "Dept-Finance",
    ),
}
client.GhostCard.CreateGhostCard(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**vendorId:** `int64` — ID of the vendor who receives the card. The vendor must belong to the paypoint and have an active status.
    
</dd>
</dl>

<dl>
<dd>

**expenseLimit:** `float64` — Spending limit for the card. Must be greater than `0` and can't exceed the paypoint's configured payout credit limit.
    
</dd>
</dl>

<dl>
<dd>

**expirationDate:** `*string` — Requested expiration date for the card. If not provided, defaults to 30 days from creation.
    
</dd>
</dl>

<dl>
<dd>

**amount:** `float64` — Initial load amount for the card.
    
</dd>
</dl>

<dl>
<dd>

**maxNumberOfUses:** `int` — Maximum number of times the card can be used. Ignored and set to `1` when `exactAmount` is `true`.
    
</dd>
</dl>

<dl>
<dd>

**exactAmount:** `bool` — When `true`, restricts the card to a single use. `maxNumberOfUses` is automatically set to `1` regardless of any other value provided.
    
</dd>
</dl>

<dl>
<dd>

**expenseLimitPeriod:** `string` — Time period over which `expenseLimit` applies (for example, `monthly` or `weekly`).
    
</dd>
</dl>

<dl>
<dd>

**billingCycle:** `string` — Billing cycle identifier.
    
</dd>
</dl>

<dl>
<dd>

**billingCycleDay:** `string` — Day within the billing cycle.
    
</dd>
</dl>

<dl>
<dd>

**dailyTransactionCount:** `int` — Maximum number of transactions allowed per day.
    
</dd>
</dl>

<dl>
<dd>

**dailyAmountLimit:** `float64` — Maximum total spend allowed per day.
    
</dd>
</dl>

<dl>
<dd>

**transactionAmountLimit:** `int` — Maximum spend allowed per single transaction.
    
</dd>
</dl>

<dl>
<dd>

**mcc:** `*string` — Merchant Category Code to restrict where the card can be used. Must be a valid MCC if provided.
    
</dd>
</dl>

<dl>
<dd>

**tcc:** `*string` — Transaction Category Code to restrict where the card can be used. Must be a valid TCC if provided.
    
</dd>
</dl>

<dl>
<dd>

**misc1:** `*string` — Custom metadata field. Stored on the card record.
    
</dd>
</dl>

<dl>
<dd>

**misc2:** `*string` — Custom metadata field. Stored on the card record.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.GhostCard.DeleteGhostCard(CardToken) -> *payabli.DeleteGhostCardResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancels a ghost card. This is always a soft delete: Payabli keeps the card record, including its transaction history.

Canceling a ghost card frees the vendor's slot, so you can issue a new ghost card to the same vendor. A card canceled with this endpoint can't be used, reactivated, or canceled again.

Requires the `vcard_delete` permission.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.GhostCard.DeleteGhostCard(
    context.TODO(),
    "gc_abc123def456",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cardToken:** `string` — Token that identifies the ghost card to cancel. This is the `ReferenceId` returned when the card was created.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.GhostCard.UpdateCard(Entry, request) -> *payabli.PayabliApiResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the status of a virtual card or a ghost card under a paypoint. For a ghost card, use
this endpoint to pause (`Inactive`), unpause (`Active`), or cancel (`Cancelled`) the card.
The card must belong to the paypoint in `entry`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UpdateCardRequestBody{
    CardToken: "gc_abc123def456",
    Status: payabli.CardStatusInactive.Ptr(),
}
client.GhostCard.UpdateCard(
    context.TODO(),
    "8cfec329267",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `payabli.Entry` — The entity's entrypoint identifier. [Learn more](/developers/api-reference/api-overview#entrypoint-vs-entry)
    
</dd>
</dl>

<dl>
<dd>

**cardToken:** `string` — Token that uniquely identifies the card. This is the `ReferenceId` returned when the card was created.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*payabli.CardStatus` — The new status to set on the card.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## MoneyOut
<details><summary><code>client.MoneyOut.AuthorizeOut(request) -> *payabli.AuthCapturePayoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Authorizes a transaction for payout.

If you don't pass `autoCapture` with a value of `true`, authorized transactions aren't flagged for settlement until captured. Use the `referenceId` returned in the response to capture the transaction.

When `autoCapture` is `true`, Payabli captures the transaction asynchronously after authorization. The response confirms only that the transaction was authorized; it doesn't confirm that capture succeeded. To confirm capture, listen for the [`payout_transaction_approvedcaptured`](/developers/webhooks/payout-transaction-approved-captured) webhook event.

If a velocity fraud alert is triggered, the endpoint returns a `202` response with `responseCode` `9051`, and the authorization is held for risk review rather than rejected. If a risk policy blocks the transaction, the endpoint returns a `422` response with `responseCode` `9005`, a terminal rejection.

For check payouts, Payabli validates the remit (mailing) address at authorization. If the address fails deliverability validation, the endpoint returns a `422` response and doesn't charge the paypoint. Correct the address and re-authorize. Other payout rails (ACH, RTP, virtual card, wire, and managed payables) aren't affected.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RequestOutAuthorize{
    Body: &payabli.AuthorizePayoutBody{
        EntryPoint: "8cfec329267",
        OrderDescription: payabli.String(
            "Window Painting",
        ),
        PaymentMethod: &payabli.AuthorizePaymentMethod{
            Method: "managed",
        },
        PaymentDetails: &payabli.RequestOutAuthorizePaymentDetails{
            TotalAmount: payabli.Float64(
                47,
            ),
            Unbundled: payabli.Bool(
                false,
            ),
        },
        VendorData: &payabli.RequestOutAuthorizeVendorData{
            VendorNumber: payabli.String(
                "VEN-123",
            ),
        },
        InvoiceData: []*payabli.RequestOutAuthorizeInvoiceData{
            &payabli.RequestOutAuthorizeInvoiceData{
                BillId: int64(54323),
            },
        },
        AutoCapture: payabli.Bool(
            true,
        ),
    },
}
client.MoneyOut.AuthorizeOut(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**allowDuplicatedBills:** `*bool` — When `true`, the authorization bypasses the requirement for unique bills, identified by vendor invoice number. This allows you to make more than one payout authorization for a bill, like a split payment.
    
</dd>
</dl>

<dl>
<dd>

**doNotCreateBills:** `*bool` — When `true`, Payabli won't automatically create a bill for this payout transaction.
    
</dd>
</dl>

<dl>
<dd>

**sameDayAch:** `*bool` 

When `true`, Payabli authorizes the payout for same-day ACH processing instead of standard ACH. Same-day ACH must be enabled for the paypoint, otherwise the authorization fails with a `400` response and `responseCode` `3492`. Only ACH payouts honor this flag. Wire and RTP payouts ignore it.

Same-day ACH has a daily cutoff. Capture the transaction before the cutoff, or pass `autoConvertSameDayAch` with a value of `true` when you capture it.
    
</dd>
</dl>

<dl>
<dd>

**updateVendorPaymentMethod:** `*bool` — When `true`, Payabli sets the vendor's preferred payment method (`PaymentMethod`) to the method used in this payout. It doesn't change the vendor's default stored method.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.AuthorizePayoutBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.CancelAllOut(request) -> *payabli.CaptureAllOutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancels an array of payout transactions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := []string{
    "129-230",
    "129-219",
}
client.MoneyOut.CancelAllOut(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `[]string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.CancelOutGet(ReferenceId) -> *payabli.PayabliApiResponse0000</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel a payout transaction by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyOut.CancelOutGet(
    context.TODO(),
    "129-219",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**referenceId:** `string` — The ID for the payout transaction.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.CancelOutDelete(ReferenceId) -> *payabli.PayabliApiResponse0000</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel a payout transaction by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyOut.CancelOutDelete(
    context.TODO(),
    "129-219",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**referenceId:** `string` — The ID for the payout transaction.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.CaptureAllOut(request) -> *payabli.CaptureAllOutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Captures an array of authorized payout transactions for settlement. The maximum number of transactions that can be captured in a single request is 500.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CaptureAllOutRequest{
    Body: []string{
        "129-230",
        "129-219",
    },
}
client.MoneyOut.CaptureAllOut(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**autoConvertSameDayAch:** `*bool` 

Controls what happens to a payout authorized with `sameDayACH` set to `true` when you capture it after the same-day ACH cutoff. When `true`, Payabli converts the payout to a standard ACH payment and captures it. When `false`, the capture is declined.

This parameter has no effect on payouts that weren't authorized for same-day ACH.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**request:** `[]string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.CaptureOut(ReferenceId) -> *payabli.AuthCapturePayoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Captures a single authorized payout transaction by ID. If the transaction was authorized with `autoCapture` set to `true`, you don't need to call this endpoint to capture the transaction for processing.

If a velocity fraud alert is triggered, the endpoint returns a `202` response with `responseCode` `9051`, and the capture is held for risk review rather than rejected. If a risk policy blocks the transaction, the endpoint returns a `422` response with `responseCode` `9005`, a terminal rejection.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CaptureOutRequest{}
client.MoneyOut.CaptureOut(
    context.TODO(),
    "129-219",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**referenceId:** `string` — The ID for the payout transaction.
    
</dd>
</dl>

<dl>
<dd>

**autoConvertSameDayAch:** `*bool` 

Controls what happens to a payout authorized with `sameDayACH` set to `true` when you capture it after the same-day ACH cutoff. When `true`, Payabli converts the payout to a standard ACH payment and captures it. When `false`, the capture is declined.

This parameter has no effect on payouts that weren't authorized for same-day ACH.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.Payout(request) -> *payabli.AuthCapturePayoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Authorizes a payout and captures it in the same request, returning the capture result. Use this endpoint when you need the capture outcome synchronously: it does the same work as calling `POST /MoneyOut/authorize` followed by `GET /MoneyOut/capture/{referenceId}`, in a single call.

Risk and fraud review runs at both the authorize and capture stages, exactly as it does for the two-call flow.

Payabli ignores the `autoCapture` field in the request body, since this endpoint always captures inline.

If the capture fails, the payout stays authorized. Retry the capture with `GET /MoneyOut/capture/{referenceId}` using the `referenceId` from the error response rather than resubmitting, which would create a second payout. See the [Manage payouts guide](/guides/pay-out-developer-payouts-manage#authorize-and-capture-in-one-call) for details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.PayoutRequest{
    Body: &payabli.AuthorizePayoutBody{
        EntryPoint: "8cfec329267",
        OrderDescription: payabli.String(
            "Window Painting",
        ),
        PaymentMethod: &payabli.AuthorizePaymentMethod{
            Method: "managed",
        },
        PaymentDetails: &payabli.RequestOutAuthorizePaymentDetails{
            TotalAmount: payabli.Float64(
                47,
            ),
        },
        VendorData: &payabli.RequestOutAuthorizeVendorData{
            VendorNumber: payabli.String(
                "VEN-123",
            ),
        },
        InvoiceData: []*payabli.RequestOutAuthorizeInvoiceData{
            &payabli.RequestOutAuthorizeInvoiceData{
                BillId: int64(54323),
            },
        },
    },
}
client.MoneyOut.Payout(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sameDayAch:** `*bool` 

When `true`, Payabli authorizes the payout for same-day ACH processing instead of standard ACH. Same-day ACH must be enabled for the paypoint, otherwise the authorization fails with a `400` response and `responseCode` `3492`. Only ACH payouts honor this flag. Wire and RTP payouts ignore it.

Because this endpoint captures immediately, pass `autoConvertSameDayAch` with a value of `true` to fall back to standard ACH if the capture runs after the same-day ACH cutoff.
    
</dd>
</dl>

<dl>
<dd>

**doNotCreateBills:** `*bool` — When `true`, Payabli won't automatically create a bill for this payout transaction.
    
</dd>
</dl>

<dl>
<dd>

**allowDuplicatedBills:** `*bool` — When `true`, the payout bypasses the requirement for unique bills, identified by vendor invoice number. This allows you to make more than one payout for a bill, like a split payment.
    
</dd>
</dl>

<dl>
<dd>

**updateVendorPaymentMethod:** `*bool` — When `true`, Payabli sets the vendor's preferred payment method (`PaymentMethod`) to the method used in this payout. It doesn't change the vendor's default stored method.
    
</dd>
</dl>

<dl>
<dd>

**autoConvertSameDayAch:** `*bool` 

Controls what happens to a payout authorized with `sameDayACH` set to `true` when the capture runs after the same-day ACH cutoff. When `true`, Payabli converts the payout to a standard ACH payment and captures it. When `false`, the capture is declined.

This parameter has no effect on payouts that weren't authorized for same-day ACH.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*payabli.AuthorizePayoutBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.PayoutDetails(TransId) -> *payabli.BillDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns details for a processed money out transaction.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyOut.PayoutDetails(
    context.TODO(),
    "45-as456777hhhhhhhhhh77777777-324",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — ReferenceId for the transaction (PaymentId).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.VCardGet(CardToken) -> *payabli.VCardGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves vCard details for a single card in an entrypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyOut.VCardGet(
    context.TODO(),
    "20230403315245421165",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cardToken:** `string` — ID for a virtual card.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.RenewVCard(CardToken, request) -> *payabli.RenewVCardResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Renews an expired or expiring virtual card by extending its expiration date to a future month.

The card must be a virtual card that hasn't been fully used. The new expiration date must be in `MM-YYYY` or `MM/YYYY` format and no more than 2 years and 363 days in the future. The card expires on the last day of the month you specify.

On success, `referenceId` holds the renewed card's token (the card processor may issue a new token). The response reuses the standard payout result object, so the payment-transaction fields it carries don't apply to renewal and always return `null`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RenewVCardRequest{
    ExpirationDate: "12-2027",
}
client.MoneyOut.RenewVCard(
    context.TODO(),
    "20231206142225226104",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cardToken:** `string` — ID for the virtual card to renew.
    
</dd>
</dl>

<dl>
<dd>

**expirationDate:** `string` — The new expiration date for the virtual card, in `MM-YYYY` or `MM/YYYY` format. The card expires on the last day of the month you specify. The date can't be more than 2 years and 363 days in the future.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.SendVCardLink(request) -> *payabli.OperationResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a virtual card link via email to the vendor associated with the `transId`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.SendVCardLinkRequest{
    TransId: "01K33Z6YQZ6GD5QVKZ856MJBSC",
}
client.MoneyOut.SendVCardLink(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — The transaction ID of the virtual card payout. The ID is returned as `ReferenceId` in the response when you authorize a payout with POST /MoneyOut/authorize.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.GetCheckImage(AssetName) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the image of a check associated with a processed transaction.
The check image is returned in the response body as a base64-encoded string.
The check image is only available for payouts that have been processed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyOut.GetCheckImage(
    context.TODO(),
    "check133832686289732320_01JKBNZ5P32JPTZY8XXXX000000.pdf",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**assetName:** `string` 

Name of the check asset to retrieve. This is returned as `filename` in the `CheckData` object
in the response when you make a GET request to `/MoneyOut/details/{transId}`.
```
    "CheckData": {
      "ftype": "PDF",
      "filename": "check133832686289732320_01JKBNZ5P32JPTZY8XXXX000000.pdf",
      "furl": "",
      "fContent": ""
  }
```
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.UpdateCheckPaymentStatus(TransId, CheckPaymentStatus) -> *payabli.PayabliApiResponse00Responsedatanonobject</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the status of a processed check payment transaction. This endpoint handles the status transition, updates related bills, creates audit events, and triggers notifications.

The transaction must meet all of the following criteria:
- **Status**: Must be in Processing or Processed status.
- **Payment method**: Must be a check payment method.

### Allowed status values

| Value | Status | Description |
|-------|--------|-------------|
| `0` | Cancelled/Voided | Cancels the check transaction. Reverts associated bills to their previous state (Approved or Active), creates a "Cancelled" event, or a "Cancelled - stop payment" event when Payabli places a stop payment on the check, and sends a `payout_transaction_voidedcancelled` notification if the notification is enabled. |
| `5` | Paid | Marks the check transaction as paid. Updates associated bills to "Paid" status, creates "Paid" events, and sends a `payout_transaction_paid` notification if the notification is enabled. |
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyOut.UpdateCheckPaymentStatus(
    context.TODO(),
    "TRANS123456",
    payabli.AllowedCheckPaymentStatusPaid.Ptr(),
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — The Payabli transaction ID for the check payment.
    
</dd>
</dl>

<dl>
<dd>

**checkPaymentStatus:** `*payabli.AllowedCheckPaymentStatus` — The new status to apply to the check transaction. To mark a check as `Paid`, send 5. To mark a check as `Cancelled`, send 0.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.GetNextCheckNumber(PaypointId, AccountId) -> *payabli.NextCheckNumberResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a suggested check number for the next check payout from a paypoint's funding account. Payabli suggests the highest check number on the account's check payouts plus one, or `1` if the account has no check history. Canceled check payouts don't count toward the highest number.


Use the suggested value with the `checkNumber` field when you reissue a check, or when you create a new check payout.


Errors return HTTP `400`: `3005` when the paypoint ID is invalid or inactive, and `3758` when the account ID isn't valid for the paypoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.MoneyOut.GetNextCheckNumber(
    context.TODO(),
    int64(3040),
    "123-456",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paypointId:** `int64` — The ID of the paypoint that owns the funding account.
    
</dd>
</dl>

<dl>
<dd>

**accountId:** `string` — The `accountId` of the bank account linked to the paypoint's check service, such as `123-456`. Find it in the paypoint's bank account details (`BankData`).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.MoneyOut.ReissueOut(request) -> *payabli.ReissuePayoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reissues a payout transaction with a new payment method. This creates a new transaction linked to the original and marks the original transaction as reissued.

Whether the original transaction can be reissued depends on its payment method: an ACH payout only after it's **Returned**, a check only when **Processed**, and a virtual card only when **Processing** or **Processed** and the vendor hasn't used the card. Wire and RTP payouts can't be reissued. Check that the payout's `allowedActions` includes `reissue` before calling this endpoint. The payment method in the request body is used directly. The endpoint doesn't fall back to vendor-managed payment methods.

The new transaction goes through the standard authorize-and-capture flow automatically. Both the original and new transactions are linked through their event histories for audit purposes.

The reissue request doesn't accept a service fee. Payabli always charges the fee configured in the paypoint's ACH payout pricing, even when the pricing allows fee overrides. The new transaction keeps the original payout's total amount. The vendor receives that amount minus the configured fee.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ReissueOutRequest{
    TransId: "129-219",
    PaymentMethod: &payabli.ReissuePaymentMethod{
        Method: "ach",
        AchHolder: payabli.String(
            "Acme Corp",
        ),
        AchRouting: payabli.String(
            "021000021",
        ),
        AchAccount: payabli.String(
            "9876543210",
        ),
        AchAccountType: payabli.String(
            "savings",
        ),
        AchHolderType: payabli.AchHolderTypeBusiness.Ptr(),
    },
}
client.MoneyOut.ReissueOut(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transId:** `string` — The transaction ID of the payout to reissue.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**paymentMethod:** `*payabli.ReissuePaymentMethod` 
    
</dd>
</dl>

<dl>
<dd>

**checkNumber:** `*payabli.VendorCheckNumber` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Funding
<details><summary><code>client.Funding.DepositFunds(request) -> *payabli.DepositFundsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deposits funds into a paypoint's available payout balance. Deposited funds enter a pending state and aren't available for instant payouts until confirmed through FBO reconciliation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.DepositFundsRequest{
    Amount: 1500,
    Entrypoint: "48acde49",
    AccountId: "333",
}
client.Funding.DepositFunds(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**amount:** `float64` — The amount to deposit, in dollars. Must be greater than zero.
    
</dd>
</dl>

<dl>
<dd>

**entrypoint:** `payabli.Entrypointfield` — The entry point identifier for the paypoint receiving the deposit.
    
</dd>
</dl>

<dl>
<dd>

**accountId:** `string` — The remittance account ID to withdraw funds from.
    
</dd>
</dl>

<dl>
<dd>

**paypointId:** `*payabli.PaypointId` — The paypoint ID. Optional if the entry point uniquely identifies the paypoint.
    
</dd>
</dl>

<dl>
<dd>

**sameDayAch:** `*bool` — When `true` and the request is submitted before 2 PM ET, the deposit processes as same-day ACH. If the request is submitted after 2 PM ET, it processes as standard ACH regardless of this flag.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Wallet
<details><summary><code>client.Wallet.ConfigureApplePayOrganization(request) -> *payabli.ConfigureApplePayOrganizationApiResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Configure and activate Apple Pay for a Payabli organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ConfigureOrganizationRequestApplePay{
    Cascade: payabli.Bool(
        true,
    ),
    IsEnabled: payabli.Bool(
        true,
    ),
    OrgId: payabli.Int64(
        int64(900123),
    ),
}
client.Wallet.ConfigureApplePayOrganization(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cascade:** `*payabli.Cascade` 
    
</dd>
</dl>

<dl>
<dd>

**isEnabled:** `*payabli.IsEnabled` 
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `*payabli.OrganizationId` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Wallet.ConfigureApplePayPaypoint(request) -> *payabli.ConfigureApplePaypointApiResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Configure and activate Apple Pay for a Payabli paypoint
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ConfigurePaypointRequestApplePay{
    Entry: payabli.String(
        "8cfec329267",
    ),
    IsEnabled: payabli.Bool(
        true,
    ),
}
client.Wallet.ConfigureApplePayPaypoint(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `*payabli.Entry` 
    
</dd>
</dl>

<dl>
<dd>

**isEnabled:** `*payabli.IsEnabled` — When `true`, Apple Pay is enabled.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Wallet.ConfigureGooglePayOrganization(request) -> *payabli.ConfigureApplePayOrganizationApiResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Configure and activate Google Pay for a Payabli organization
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ConfigureOrganizationRequestGooglePay{
    Cascade: payabli.Bool(
        true,
    ),
    IsEnabled: payabli.Bool(
        true,
    ),
    OrgId: payabli.Int64(
        int64(900123),
    ),
}
client.Wallet.ConfigureGooglePayOrganization(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cascade:** `*payabli.Cascade` 
    
</dd>
</dl>

<dl>
<dd>

**isEnabled:** `*payabli.IsEnabled` 
    
</dd>
</dl>

<dl>
<dd>

**orgId:** `*payabli.OrganizationId` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Wallet.ConfigureGooglePayPaypoint(request) -> *payabli.ConfigureGooglePaypointApiResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Configure and activate Google Pay for a Payabli paypoint
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ConfigurePaypointRequestGooglePay{
    Entry: payabli.String(
        "8cfec329267",
    ),
    IsEnabled: payabli.Bool(
        true,
    ),
}
client.Wallet.ConfigureGooglePayPaypoint(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**entry:** `*payabli.Entry` 
    
</dd>
</dl>

<dl>
<dd>

**isEnabled:** `*payabli.IsEnabled` — When `true`, Google Pay is enabled.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## PayoutSubscription
<details><summary><code>client.PayoutSubscription.CreatePayoutSubscription(request) -> *payabli.AddPayoutSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a payout subscription to automatically send payouts to a vendor on a recurring schedule. See [Manage payout subscriptions](/guides/pay-out-developer-payout-subscriptions-manage) for a step-by-step guide. Temporary API tokens can't call this endpoint, and a request made with one returns HTTP `401` with response code `9001`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.RequestPayoutSchedule{
    EntryPoint: "8cfec329267",
    PaymentMethod: &payabli.AuthorizePaymentMethod{
        Method: "ach",
        AchHolder: payabli.String(
            "Herman Coatings",
        ),
        AchRouting: payabli.String(
            "021000021",
        ),
        AchAccount: payabli.String(
            "3453445666",
        ),
        AchAccountType: payabli.String(
            "checking",
        ),
    },
    PaymentDetails: &payabli.PayoutPaymentDetail{
        TotalAmount: 500,
        ServiceFee: payabli.Float64(
            0,
        ),
        Currency: payabli.String(
            "USD",
        ),
    },
    VendorData: &payabli.RequestOutAuthorizeVendorData{
        VendorId: payabli.Int(
            456,
        ),
    },
    BillData: []*payabli.BillPayOutDataRequest{
        &payabli.BillPayOutDataRequest{
            DueDate: payabli.Time(
                payabli.MustParseDate(
                    "2027-08-15",
                ),
            ),
            InvoiceDate: payabli.Time(
                payabli.MustParseDate(
                    "2027-08-01",
                ),
            ),
            InvoiceNumber: payabli.String(
                "INV-2345",
            ),
            NetAmount: payabli.String(
                "500",
            ),
        },
    },
    ScheduleDetails: &payabli.PayoutScheduleDetail{
        StartDate: payabli.String(
            "01/01/2027",
        ),
        EndDate: payabli.String(
            "12/31/2027",
        ),
        Frequency: payabli.FrequencyMonthly.Ptr(),
    },
}
client.PayoutSubscription.CreatePayoutSubscription(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**entryPoint:** `payabli.Entrypointfield` 
    
</dd>
</dl>

<dl>
<dd>

**subdomain:** `*payabli.Subdomain` 
    
</dd>
</dl>

<dl>
<dd>

**accountId:** `*payabli.AccountId` 
    
</dd>
</dl>

<dl>
<dd>

**source:** `*payabli.Source` 
    
</dd>
</dl>

<dl>
<dd>

**setPause:** `*payabli.PayoutSetPause` 
    
</dd>
</dl>

<dl>
<dd>

**paymentMethod:** `*payabli.AuthorizePaymentMethod` — Payment method for the payout subscription. Supports `ach`, `vcard`, and `check`. The `managed` method isn't supported for payout subscriptions.
    
</dd>
</dl>

<dl>
<dd>

**paymentDetails:** `*payabli.PayoutPaymentDetail` — Object describing details of the payout.
    
</dd>
</dl>

<dl>
<dd>

**vendorData:** `*payabli.RequestOutAuthorizeVendorData` — Object identifying the vendor for this subscription. Only a `vendorId` or `vendorNumber` is needed to link to an existing vendor.
    
</dd>
</dl>

<dl>
<dd>

**billData:** `[]*payabli.BillPayOutDataRequest` — Array of bills associated with the payout subscription. If omitted and `doNotCreateBills` isn't set to `true`, the system creates a bill automatically.
    
</dd>
</dl>

<dl>
<dd>

**scheduleDetails:** `*payabli.PayoutScheduleDetail` — Object describing the schedule for the payout subscription.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PayoutSubscription.GetPayoutSubscription(Id) -> *payabli.GetPayoutSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single payout subscription's details. See [Manage payout subscriptions](/guides/pay-out-developer-payout-subscriptions-manage) for more information. With a public API token or a temporary token, personal fields return `null`. See [API tokens](/developers/api-tokens#personal-data-and-public-or-temporary-tokens).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.PayoutSubscription.GetPayoutSubscription(
    context.TODO(),
    int64(42),
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `int64` — The payout subscription ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PayoutSubscription.UpdatePayoutSubscription(Id, request) -> *payabli.UpdatePayoutSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a payout subscription's details. See [Manage payout subscriptions](/guides/pay-out-developer-payout-subscriptions-manage) for more information. Temporary API tokens can't call this endpoint, and a request made with one returns HTTP `401` with response code `9001`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UpdatePayoutSubscriptionBody{
    SetPause: payabli.Bool(
        true,
    ),
}
client.PayoutSubscription.UpdatePayoutSubscription(
    context.TODO(),
    int64(42),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `int64` — The payout subscription ID.
    
</dd>
</dl>

<dl>
<dd>

**setPause:** `*payabli.PayoutSetPause` 
    
</dd>
</dl>

<dl>
<dd>

**paymentDetails:** `*payabli.PayoutPaymentDetail` — Object describing details of the payout.
    
</dd>
</dl>

<dl>
<dd>

**paymentMethod:** `*payabli.AuthorizePaymentMethod` 
    
</dd>
</dl>

<dl>
<dd>

**scheduleDetails:** `*payabli.PayoutScheduleDetail` — Object describing the schedule for the payout subscription.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.PayoutSubscription.DeletePayoutSubscription(Id) -> *payabli.DeletePayoutSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a payout subscription and prevents future payouts. See [Manage payout subscriptions](/guides/pay-out-developer-payout-subscriptions-manage) for more information. Temporary API tokens can't call this endpoint, and a request made with one returns HTTP `401` with response code `9001`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.PayoutSubscription.DeletePayoutSubscription(
    context.TODO(),
    int64(42),
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `int64` — The payout subscription ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## ChargeBacks
<details><summary><code>client.ChargeBacks.AddResponse(Id, request) -> *payabli.AddResponseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Add a response to a chargeback or ACH return.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ResponseChargeBack{
    IdempotencyKey: payabli.String(
        "6B29FC40-CA47-1067-B31D-00DD010662DA",
    ),
}
client.ChargeBacks.AddResponse(
    context.TODO(),
    int64(1000000),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `int64` — ID of the chargeback or return record.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*payabli.IdempotencyKey` — _Optional but recommended_ A unique ID that you can include to prevent duplicating objects or transactions in the case that a request is sent more than once. This key isn't generated in Payabli, you must generate it yourself. This key persists for 2 minutes. After 2 minutes, you can reuse the key if needed.
    
</dd>
</dl>

<dl>
<dd>

**attachments:** `*payabli.Attachments` — Array of attached files to response.
    
</dd>
</dl>

<dl>
<dd>

**contactEmail:** `*payabli.Email` — Email of response submitter.
    
</dd>
</dl>

<dl>
<dd>

**contactName:** `*string` — Name of response submitter
    
</dd>
</dl>

<dl>
<dd>

**notes:** `*string` — Response notes
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ChargeBacks.GetChargeback(Id) -> *payabli.ChargebackQueryRecords</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a chargeback record and its details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.ChargeBacks.GetChargeback(
    context.TODO(),
    int64(1000000),
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `int64` — ID of the chargeback or return record. This is returned as `chargebackID` in the [ReceivedChargeBack](/developers/webhooks/payops-chargeback-received) and [ReceivedAchReturn](/developers/webhooks/payops-ach-return-received) webhook notifications.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ChargeBacks.GetChargebackAttachment(Id, FileName) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a chargeback attachment file by its file name.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.ChargeBacks.GetChargebackAttachment(
    context.TODO(),
    int64(1000000),
    "fileName",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `int64` — The ID of chargeback or return record.
    
</dd>
</dl>

<dl>
<dd>

**fileName:** `string` — The chargeback attachment's file name.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Case Management
<details><summary><code>client.CaseManagement.ValidateBankAccountChange(PaypointId, request) -> *payabli.PreCreationValidationResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Validates a bank account change for a paypoint without creating a case.
Runs the same checks the create endpoint runs, and returns blocking
conditions and warnings. Blocking conditions prevent creation; warnings
don't.

Available to both Platform and Enterprise Partners.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ValidateBankAccountChangeRequest{
    RoutingNumber: "123456789",
    AccountNumber: "987654321",
    AccountType: "checking",
    BankAccountHolderType: "business",
    BankAccountFunction: payabli.CaseManagementBankAccountFunctionDeposits,
    Services: &payabli.BankAccountServices{
        MoneyIn: []payabli.CaseManagementMoneyInService{
            payabli.CaseManagementMoneyInServiceAch,
        },
        MoneyOut: []payabli.CaseManagementMoneyOutService{
            payabli.CaseManagementMoneyOutServiceAch,
        },
    },
}
client.CaseManagement.ValidateBankAccountChange(
    context.TODO(),
    int64(3040),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paypointId:** `int64` — The paypoint's numeric identifier.
    
</dd>
</dl>

<dl>
<dd>

**routingNumber:** `string` — The 9-digit bank routing number.
    
</dd>
</dl>

<dl>
<dd>

**accountNumber:** `string` — The bank account number (4 to 17 digits).
    
</dd>
</dl>

<dl>
<dd>

**accountType:** `string` — The account type. Must be `checking` or `savings`.
    
</dd>
</dl>

<dl>
<dd>

**bankAccountHolderType:** `string` — The account holder type. Must be `personal` or `business`.
    
</dd>
</dl>

<dl>
<dd>

**bankAccountFunction:** `*payabli.CaseManagementBankAccountFunction` 
    
</dd>
</dl>

<dl>
<dd>

**services:** `*payabli.BankAccountServices` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CaseManagement.CreateBankAccountChange(PaypointId, request) -> *payabli.CaseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a bank-account-change case for a paypoint. The account and
routing numbers are validated and tokenized before the case is saved —
the raw numbers are never stored or returned. The account holder name is
taken from the paypoint's legal name. On success the case is created in
`Submitted` and asynchronous verification starts.

Available to both Platform and Enterprise Partners.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.CreateBankAccountChangeCaseRequest{
    Nickname: "Main Settlement Account",
    BankName: "First National Bank",
    RoutingNumber: "123456789",
    AccountNumber: "987654321",
    AccountType: "checking",
    BankAccountHolderType: "business",
    BankAccountFunction: payabli.CaseManagementBankAccountFunctionDeposits,
    Services: &payabli.BankAccountServices{
        MoneyIn: []payabli.CaseManagementMoneyInService{
            payabli.CaseManagementMoneyInServiceAch,
        },
        MoneyOut: []payabli.CaseManagementMoneyOutService{
            payabli.CaseManagementMoneyOutServiceAch,
        },
    },
    Default: true,
}
client.CaseManagement.CreateBankAccountChange(
    context.TODO(),
    int64(3040),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**paypointId:** `int64` — The paypoint's numeric identifier.
    
</dd>
</dl>

<dl>
<dd>

**nickname:** `string` — A label for the account.
    
</dd>
</dl>

<dl>
<dd>

**bankName:** `string` — The name of the bank.
    
</dd>
</dl>

<dl>
<dd>

**routingNumber:** `string` — The 9-digit bank routing number.
    
</dd>
</dl>

<dl>
<dd>

**accountNumber:** `string` — The bank account number (4 to 17 digits).
    
</dd>
</dl>

<dl>
<dd>

**accountType:** `string` — The account type. Must be `checking` or `savings`.
    
</dd>
</dl>

<dl>
<dd>

**bankAccountHolderType:** `string` — The account holder type. Must be `personal` or `business`.
    
</dd>
</dl>

<dl>
<dd>

**bankAccountFunction:** `*payabli.CaseManagementBankAccountFunction` 
    
</dd>
</dl>

<dl>
<dd>

**services:** `*payabli.BankAccountServices` 
    
</dd>
</dl>

<dl>
<dd>

**default_:** `bool` — Whether this is the default account for the selected services.
    
</dd>
</dl>

<dl>
<dd>

**scheduleFor:** `*time.Time` 

When to run the change, as a UTC timestamp (trailing `Z`). Must be at
least 1 hour and at most 30 days in the future. Omit to run as soon as
the case is approved.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CaseManagement.GetCase(Uuid) -> *payabli.CaseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a case by its UUID, including its current state, parameters,
state history, verification metadata, and attachments.

Available to both Platform and Enterprise Partners.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.CaseManagement.GetCase(
    context.TODO(),
    "9c2b7e14-3a5f-4d21-b8e0-1f6a4c9d2e70",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `string` — The case's UUID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CaseManagement.ListCases(OrganizationId) -> *payabli.CaseListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists cases for an organization, climbing the platform org hierarchy.
Supports pagination and sorting through query parameters, and filtering
through repeatable `parameters[field(op)]=value` query parameters (for
example `parameters[state(in)]=Assigned|PendingReview`). Filterable
fields include `state`, `caseType`, `paypointId`, `createdAt`,
`updatedAt`, `scheduleFor`, and `createdBy`.

Available to both Platform and Enterprise Partners.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListCasesCaseManagementRequest{
    FromRecord: payabli.Int(
        0,
    ),
    LimitRecord: payabli.Int(
        20,
    ),
}
client.CaseManagement.ListCases(
    context.TODO(),
    int64(900123),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organizationId:** `int64` — The organization's numeric identifier.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int` — The zero-based index of the first record to return.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int` — The maximum number of records to return (1 to 200).
    
</dd>
</dl>

<dl>
<dd>

**sortBy:** `*string` — Sort expression, such as `desc(createdAt)` or `asc(state)`. Defaults to `desc(createdAt)`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CaseManagement.ListMessages(CaseUuid) -> *payabli.MessagePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the notes on a case, ordered oldest to newest. Cursor-paginated.

Available to both Platform and Enterprise Partners.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListMessagesCaseManagementRequest{}
client.CaseManagement.ListMessages(
    context.TODO(),
    "9c2b7e14-3a5f-4d21-b8e0-1f6a4c9d2e70",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**caseUuid:** `string` — The case's UUID.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` — The maximum number of notes to return (default 50, max 200).
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — An opaque cursor for the next page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CaseManagement.PostMessage(CaseUuid, request) -> *payabli.PostedMessage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds a note to a case.

Available to both Platform and Enterprise Partners.

This endpoint is in development and not yet available for API use. To
add a note for now, use Case Management in the
[Payabli Portal](/guides/pay-ops-portal-bank-account-changes-manage).
To read existing notes on a case, use
[List case notes](/developers/api-reference/caseManagement/list-case-notes).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.PostCaseMessageRequest{
    Content: "Reviewed supporting documents; account ownership confirmed.",
}
client.CaseManagement.PostMessage(
    context.TODO(),
    "9c2b7e14-3a5f-4d21-b8e0-1f6a4c9d2e70",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**caseUuid:** `string` — The case's UUID.
    
</dd>
</dl>

<dl>
<dd>

**content:** `string` — The note text (1 to 4000 characters).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CaseManagement.ListTransitions(Uuid) -> *payabli.AvailableTransitionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the review actions currently available on a case. The list is
empty when no user action is available (for example while the case is
mid-automation).

Available to both Platform and Enterprise Partners, though only
Enterprise Partners can fire the returned actions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.CaseManagement.ListTransitions(
    context.TODO(),
    "9c2b7e14-3a5f-4d21-b8e0-1f6a4c9d2e70",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `string` — The case's UUID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CaseManagement.Transition(Uuid, request) -> *payabli.CaseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fires a review action on a case, such as `Approve`, `Deny`, `Escalate`,
or `RequestReview`. Assigning a case uses the dedicated assign endpoint,
not this one. Firing an action that isn't valid for the case's current
state returns `409`.

Available to Enterprise Partners only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.TransitionCaseRequest{
    Trigger: payabli.CaseTriggerApprove,
    Reason: "Account ownership confirmed with the merchant by phone.",
}
client.CaseManagement.Transition(
    context.TODO(),
    "9c2b7e14-3a5f-4d21-b8e0-1f6a4c9d2e70",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `string` — The case's UUID.
    
</dd>
</dl>

<dl>
<dd>

**trigger:** `*payabli.CaseTrigger` 
    
</dd>
</dl>

<dl>
<dd>

**reason:** `string` — The reason for the action.
    
</dd>
</dl>

<dl>
<dd>

**declineReason:** `*payabli.BankReviewDecisionReason` — The decline reason. Required when the trigger is `Deny`, and must be omitted otherwise.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CaseManagement.AssignCase(Uuid, request) -> *payabli.CaseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Assigns a case to a reviewer.

Available to Enterprise Partners only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.AssignCaseRequest{
    AssigneeId: int64(4238),
    Reason: payabli.String(
        "Routing to the risk team for review.",
    ),
}
client.CaseManagement.AssignCase(
    context.TODO(),
    "9c2b7e14-3a5f-4d21-b8e0-1f6a4c9d2e70",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `string` — The case's UUID.
    
</dd>
</dl>

<dl>
<dd>

**assigneeId:** `int64` — The numeric id of the reviewer to assign the case to.
    
</dd>
</dl>

<dl>
<dd>

**reason:** `*string` — An optional reason for the assignment.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CaseManagement.ListAttachments(CaseUuid) -> []*payabli.AttachmentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the files attached to a case.

Available to both Platform and Enterprise Partners.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.CaseManagement.ListAttachments(
    context.TODO(),
    "9c2b7e14-3a5f-4d21-b8e0-1f6a4c9d2e70",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**caseUuid:** `string` — The case's UUID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CaseManagement.UploadAttachment(CaseUuid, request) -> *payabli.AttachmentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Uploads a file to a case as multipart form data. The maximum size is
25 MiB, and the content type must be an allowed type such as PDF, PNG,
JPEG, CSV, XLSX, DOCX, or plain text.

Available to both Platform and Enterprise Partners.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.UploadAttachmentCaseManagementRequest{
    File: strings.NewReader(
        "",
    ),
}
client.CaseManagement.UploadAttachment(
    context.TODO(),
    "caseUuid",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**caseUuid:** `string` — The case's UUID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CaseManagement.GetAttachment(CaseUuid, AttachmentId) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Streams the file content of an attachment.

Available to both Platform and Enterprise Partners.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.CaseManagement.GetAttachment(
    context.TODO(),
    "caseUuid",
    "attachmentId",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**caseUuid:** `string` — The case's UUID.
    
</dd>
</dl>

<dl>
<dd>

**attachmentId:** `string` — The attachment's UUID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.CaseManagement.DeleteAttachment(CaseUuid, AttachmentId) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes an attachment from a case.

Available to both Platform and Enterprise Partners.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.CaseManagement.DeleteAttachment(
    context.TODO(),
    "caseUuid",
    "attachmentId",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**caseUuid:** `string` — The case's UUID.
    
</dd>
</dl>

<dl>
<dd>

**attachmentId:** `string` — The attachment's UUID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Billing
<details><summary><code>client.Billing.ListProfiles(OrgId) -> *payabli.BillingProfileQueryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns every billing profile that belongs to an organization. This is
the data behind the Profile Library table in the Payabli Portal.

Requires a token with the `billing_profile_read` permission; a token
without it gets `403 Forbidden`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &payabli.ListBillingProfilesRequest{
    LimitRecord: payabli.Int64(
        int64(20),
    ),
    FromRecord: payabli.Int64(
        int64(0),
    ),
}
client.Billing.ListProfiles(
    context.TODO(),
    int64(900123),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orgId:** `int64` — The organization's numeric identifier.
    
</dd>
</dl>

<dl>
<dd>

**profileName:** `*string` — Filter to profiles whose name contains this string.
    
</dd>
</dl>

<dl>
<dd>

**feeType:** `*int` 

Filter by fee type. Repeatable to match more than one. Send the enum
value (`1` Flat, `2` ICP).
    
</dd>
</dl>

<dl>
<dd>

**serviceVertical:** `*int` 

Filter by billing vertical. Repeatable to match more than one. Send
the enum value (`1` PayIn, `2` PayOut, `3` PayOps).
    
</dd>
</dl>

<dl>
<dd>

**profileId:** `*int64` — Filter to a single profile by its identifier.
    
</dd>
</dl>

<dl>
<dd>

**limitRecord:** `*int64` 

Page size. Defaults to `20`. Passing `0` returns no records — use a
positive value to page through results.
    
</dd>
</dl>

<dl>
<dd>

**fromRecord:** `*int64` — Zero-based offset into the result set. Defaults to `0`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Billing.GetProfile(ServiceGroup, EntityType, EntityId) -> *payabli.BillingProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the billing profile currently assigned to an entity, including
its billable events and fee schedules. Use it to read the pricing terms
in effect for an organization, paypoint, template, or application.

Requires a token with the `billing_profile_read` permission and access
to the requested entity; otherwise the call gets `403 Forbidden`.

If the entity exists but has no profile assigned, the call returns
`404 Not Found`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Billing.GetProfile(
    context.TODO(),
    payabli.GetProfileBillingRequestServiceGroupPayIn.Ptr(),
    payabli.GetProfileBillingRequestEntityTypeOrganization.Ptr(),
    int64(900123),
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**serviceGroup:** `*payabli.GetProfileBillingRequestServiceGroup` 

The billing vertical. Only `PayIn` and `PayOut` are accepted; any
other value returns `400 Bad Request`.
    
</dd>
</dl>

<dl>
<dd>

**entityType:** `*payabli.GetProfileBillingRequestEntityType` 

The owning entity type: `Organization`, `Paypoint`, `Template`, or
`Application`.
    
</dd>
</dl>

<dl>
<dd>

**entityId:** `int64` — The numeric identifier of the entity.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

