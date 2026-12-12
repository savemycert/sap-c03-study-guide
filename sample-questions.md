# SAP-C03 Sample Questions with Answers

20 worked practice questions for the **AWS Certified Solutions Architect – Professional (SAP-C03)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [SAP-C03 practice questions](https://www.savemycert.com/practice/aws-solutions-architect-professional/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide) on SaveMyCert.

## Question 1

*Architecture Design and Implementation Built for the Cloud*

**A payments company processes card transactions for 40,000 merchant accounts. Transactions for the same merchant must be applied in the order they were submitted, but transactions for different merchants can be processed in parallel by a fleet of consumers. Producers sometimes retry a send after a network timeout, and a retried transaction must not be applied twice. Throughput must grow as merchants are added. Which design meets these requirements?** Choose one.

- **a.** Send to an SQS FIFO queue with one fixed message group ID shared by the whole queue and content-based deduplication
- **b.** Send to an SQS standard queue with the merchant ID as the message group ID and the transaction ID in a message attribute
- **c.** Write to a Kinesis data stream with a random partition key and store each transaction ID in the record payload
- **d.** Send to an SQS FIFO queue with the merchant ID as the message group ID and the transaction ID as the deduplication ID

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A single message group orders everything, so only one message is in flight at a time across all merchants. Throughput cannot grow with the number of merchants.
- **b** ❌ On a standard queue the message group ID only marks the tenant for fair queues; it does not order messages, and standard queues can deliver a message more than once.
- **c** ❌ Kinesis orders records per shard, and a random partition key scatters one merchant across shards, so its transactions lose their order. Kinesis also does not deduplicate producer retries.
- **d** ✅ Ordering in a FIFO queue is per message group, so one group per merchant keeps each merchant in order while different groups are consumed in parallel. A deduplication ID equal to the transaction ID drops a retried send inside the five-minute deduplication interval.

**The concept.** SQS FIFO ordering is scoped to a message group; parallelism comes from having many groups, and deduplication is by deduplication ID within a five-minute interval.

**Why this is correct.** The requirement mixes three properties: per-merchant order, parallelism across merchants and suppression of retried sends. A FIFO queue with the merchant as the message group gives the first two, because consumers can work on different groups at once while each group is delivered in order. Setting the deduplication ID to the transaction ID gives the third. One fixed group serialises the whole queue, a standard queue does not order, and a random Kinesis partition key breaks the per-merchant order.

**How to reason it out**

1. Identify the ordering scope: per merchant, not global.
2. Map that scope to the FIFO message group ID so groups run in parallel.
3. Map the business identity of a send (the transaction ID) to the deduplication ID.
4. Reject designs that order globally (no scale) or not at all (standard queue, random key).

> **Exam tip:** Order by the narrowest key the business needs: one message group (or partition key) per entity, never one for everything.

</details>

📖 Learn this topic: [SAP-C03 Event-Driven, Serverless and Multi-Tenant Architecture](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-event-driven-serverless-multi-tenant-architecture/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 2

*Architecture Design and Implementation Built for the Cloud*

**An Amazon EventBridge rule sends OrderPlaced events to an AWS Lambda function that charges the customer through a payment provider. Finance found a few customers charged twice; the CloudWatch logs show the function ran twice for the same event ID a few seconds apart. The company wants to stop duplicate charges with the least change to the architecture and without losing events when the function fails. What should a solutions architect do?** Choose one.

- **a.** Add an EventBridge archive on the event bus and replay the events that failed instead of letting the rule retry them
- **b.** Record each event ID in an Amazon DynamoDB table with a conditional put before charging, and skip the charge when the ID exists
- **c.** Set the rule target retry policy to zero retry attempts and send the failed events to an Amazon SQS dead-letter queue instead
- **d.** Set the reserved concurrency of the function to one so that charges for the same order are processed one at a time

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ An archive and replay help recover lost events but do nothing about a duplicate delivery, and replays are themselves new deliveries the consumer must tolerate.
- **b** ✅ A conditional put (attribute_not_exists) makes the first delivery claim the event ID; a duplicate delivery fails the condition and returns without charging. This is the idempotency-key pattern, and it leaves retries in place.
- **c** ❌ EventBridge delivery is at least once even without retries, so duplicates can still arrive, and failed events now go straight to the dead-letter queue instead of being retried.
- **d** ❌ Serialising invocations only changes timing; the second delivery of the same event still runs and charges again after the first finishes.

**The concept.** EventBridge, SNS and SQS standard queues deliver at least once, so a consumer with side effects must be idempotent.

**Why this is correct.** Duplicate delivery is part of the EventBridge contract, so the fix belongs in the consumer. Storing the event ID with a conditional write before the side effect means only one delivery can claim the event; later deliveries see the ID and skip the charge. Disabling retries loses resilience without removing duplicates, reserved concurrency only serialises them, and an archive addresses recovery rather than duplicates.

**How to reason it out**

1. Recognise the symptom: the same event ID processed twice means at-least-once delivery.
2. Accept that delivery cannot be made exactly-once by tuning retries.
3. Make the side effect idempotent with a key that is stable across deliveries (the event ID or order ID).
4. Use a conditional write so the check and the claim happen atomically.

> **Exam tip:** At-least-once delivery is fixed in the consumer: claim a stable idempotency key with a conditional write before the side effect.

</details>

📖 Learn this topic: [SAP-C03 Event-Driven, Serverless and Multi-Tenant Architecture](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-event-driven-serverless-multi-tenant-architecture/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 3

*Architecture Design and Implementation Built for the Cloud*

**A company runs 40 microservices on a self-managed Kubernetes cluster in its data center. Teams deploy with Helm charts and Argo CD, and the platform depends on two custom Kubernetes operators. The company is moving the workload to AWS. It wants to keep the existing manifests, charts and operators unchanged and to stop operating the control plane itself. Which approach meets these requirements?** Choose one.

- **a.** Build a Kubernetes cluster on Amazon EC2 instances with kOps and keep the existing deployment tooling
- **b.** Convert each Helm chart into an Amazon ECS task definition and run the services on AWS Fargate
- **c.** Run the services on Amazon ECS with EC2 capacity providers and translate the operators into Lambda functions
- **d.** Run the services on Amazon EKS with managed node groups and keep the existing Helm and Argo CD workflow

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ kOps keeps Kubernetes compatibility, but the company would still operate the control plane on EC2, which is what it wants to stop doing.
- **b** ❌ ECS is a different orchestrator with its own API. Charts would have to be rewritten and Kubernetes operators have nothing to run against, which breaks the requirement to keep them unchanged.
- **c** ❌ Moving to ECS discards the Kubernetes API that the charts and operators depend on, and rewriting operators as Lambda functions is a rebuild, not an unchanged migration.
- **d** ✅ EKS runs upstream-conformant Kubernetes with an AWS-managed control plane, so the charts, Argo CD and the custom operators keep working while the company stops running etcd and the API servers.

**The concept.** Amazon EKS is the managed choice when an estate depends on the Kubernetes API itself; Amazon ECS is the lower-overhead choice when it does not.

**Why this is correct.** The deciding requirement is keeping Helm charts, Argo CD and custom operators unchanged while giving up control-plane operations. Only a managed, conformant Kubernetes service satisfies both: EKS. Self-managed Kubernetes on EC2 keeps compatibility but keeps the control-plane work, and any ECS design requires rewriting the Kubernetes artifacts.

**How to reason it out**

1. List what must survive the move: Kubernetes manifests, Helm, Argo CD and operators.
2. Note that operators need the Kubernetes API, which rules out ECS.
3. Separate managed Kubernetes (EKS) from self-managed Kubernetes on EC2.
4. Pick the option that keeps the API and removes control-plane operations.

> **Exam tip:** Existing Kubernetes tooling plus no control plane to run points to Amazon EKS.

</details>

📖 Learn this topic: [SAP-C03 Containers, Auto Scaling, Ingress and Edge: ECS, EKS, Fargate, VPC Lattice, ECR, Load Balancers and CloudFront](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-containers-autoscaling-ingress-edge/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 4

*Architecture Design and Implementation Built for the Cloud*

**A retail company trains a demand-forecasting model in Amazon SageMaker AI. Every night a pipeline lands a 40 GB file of store and product features in Amazon S3, and the company needs a forecast for each row by 6 AM. No application calls the model during the day, and the company does not want to pay for inference capacity that sits idle. Which inference design should a solutions architect recommend?** Choose one.

- **a.** Deploy a SageMaker AI real-time endpoint and have a nightly script send each row of the dataset to it
- **b.** Run a SageMaker AI batch transform job against the nightly S3 dataset and write the predictions back to S3
- **c.** Deploy a SageMaker AI asynchronous endpoint and submit the nightly 40 GB file as a single inference request
- **d.** Deploy a SageMaker AI serverless endpoint and have a nightly script send each row of the dataset to it

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A real-time endpoint keeps instances running around the clock, which is the idle cost the company wants to avoid, and the script has to drive millions of individual requests.
- **b** ✅ Batch transform is built for offline scoring of large datasets that are available up front. It starts the compute for the job, processes the whole file, writes results to S3 and releases the instances, so nothing runs during the day.
- **c** ❌ Asynchronous inference accepts payloads up to 1 GB per request, so a single 40 GB request does not fit. It is meant for queued individual requests, not whole-dataset scoring.
- **d** ❌ Serverless inference removes idle cost but is designed for intermittent online requests; pushing a 40 GB dataset through it row by row adds a custom driver script and per-request overhead that batch transform handles natively.

**The concept.** SageMaker AI offers four inference options; offline scoring of a dataset that already exists is the job of batch transform.

**Why this is correct.** The workload is a scheduled, whole-dataset job with no online callers. Batch transform reads the input from S3, scales out for the job, writes predictions to S3 and stops, so the company pays only while the job runs. Real-time endpoints run continuously, serverless endpoints are for sporadic online requests, and an asynchronous endpoint caps each request at 1 GB.

**How to reason it out**

1. Note that the input is a large dataset delivered once a day and nobody calls the model online.
2. Match offline, whole-dataset scoring to batch transform.
3. Reject persistent or per-request endpoints that need a custom driver or keep capacity running.
4. Check payload limits: one 40 GB request exceeds the asynchronous inference limit.

> **Exam tip:** Dataset already in S3 and no online callers: use batch transform, not an endpoint.

</details>

📖 Learn this topic: [SAP-C03 AI and ML Integration: Multi-Account Bedrock, AgentCore Agents, SageMaker AI Inference and RAG Design](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-ai-ml-integration-bedrock-agentcore-rag/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 5

*Architecture Design and Implementation Built for the Cloud*

**A financial services company runs trading workloads in a VPC and connects its single data center to AWS. The network team must design connectivity that meets these requirements:
- 10 Gbps of capacity on every path, including while a failure is in progress
- Connectivity stays redundant even while an entire Direct Connect location is unavailable
- Traffic never crosses the public internet
Which design meets these requirements?** Choose one.

- **a.** Order two 10 Gbps dedicated connections at each of two Direct Connect locations, with each connection terminating on a separate customer router
- **b.** Order one 10 Gbps dedicated connection at each of two Direct Connect locations, with each connection terminating on a separate customer router
- **c.** Order one 10 Gbps dedicated connection at each of two Direct Connect locations and add a Site-to-Site VPN over the internet as a third path
- **d.** Order four 10 Gbps dedicated connections at one Direct Connect location, grouped in two link aggregation groups on two customer routers

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ This is the maximum resiliency model. Losing one location still leaves two independent 10 Gbps connections on separate devices, so the estate stays redundant at full capacity and never uses the internet.
- **b** ❌ This is the high resiliency model. It survives the loss of one location, but the surviving location then has a single connection, so connectivity is no longer redundant during that failure.
- **c** ❌ The VPN keeps a second path after a location loss, but it runs over the public internet and a VPN tunnel cannot carry 10 Gbps, so it breaks two of the stated requirements.
- **d** ❌ Multiple connections and devices at one location protect against link and router failures, but the whole estate fails if that Direct Connect location becomes unavailable.

**The concept.** AWS describes Direct Connect resiliency in tiers: development (one location, one connection), high resiliency (one connection at each of two locations) and maximum resiliency (two connections at each of two locations, on separate devices).

**Why this is correct.** The deciding requirement is staying redundant while a whole location is down. Only the maximum resiliency model leaves two connections after a location fails. High resiliency survives the location loss but is then a single path; a single-location design of any size fails with that location; a VPN backup uses the internet and cannot provide 10 Gbps.

**How to reason it out**

1. List the failure that must still leave redundancy: an entire Direct Connect location.
2. Count what survives that failure in each design.
3. Discard designs that use the internet or cannot carry the stated bandwidth.
4. Pick the design that still has two independent full-rate connections after the location is lost.

> **Exam tip:** Redundant even during a location outage means two connections at each of two locations: the maximum resiliency model.

</details>

📖 Learn this topic: [SAP-C03 Hybrid Cloud Integration: Direct Connect Resiliency, Hybrid DNS, Data Sync, Legacy Integration and Hybrid Compute](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-hybrid-cloud-integration-direct-connect-dns/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 6

*Security, Compliance, and Governance*

**A company with 40 AWS accounts in AWS Organizations uses Okta as its workforce directory. Engineers currently sign in with IAM users in each account. The security team wants engineers to sign in once with their Okta credentials and reach every account they are entitled to. When HR disables someone in Okta, that person's AWS access must disappear without anyone editing AWS. Which actions should a solutions architect take? (Select TWO.)** Choose 2.

- **a.** Enable IAM Identity Center in the management account and set Okta as an external identity provider through SAML 2.0
- **b.** Create an Amazon Cognito user pool that federates with Okta and use its groups to choose IAM roles in each account
- **c.** Turn on automatic provisioning in IAM Identity Center and configure Okta to push users and groups through SCIM
- **d.** Create an IAM SAML identity provider for Okta in each of the 40 accounts and map Okta groups to IAM roles in each account
- **e.** Configure Okta to send just-in-time user creation attributes in the SAML assertion so Identity Center creates users at first sign-in

<details>
<summary>Show answer and explanation</summary>

**Answer: a, c**

- **a** ✅ Identity Center gives one sign-in portal for every account in the organization, and connecting Okta as the external identity source over SAML 2.0 lets engineers authenticate with their Okta credentials.
- **b** ❌ Cognito user pools authenticate users of the company's own applications. They do not provide workforce sign-in to the AWS console and CLI across an organization's accounts.
- **c** ✅ SCIM keeps the Identity Center identity store in step with Okta: when HR disables or removes a user, Okta deprovisions them, and their assignments stop working with no change made in AWS.
- **d** ❌ Per-account IAM SAML federation works for sign-in, but it means 40 providers and role mappings to maintain and no central portal; Identity Center is the multi-account design the requirements describe.
- **e** ❌ IAM Identity Center does not create users from SAML assertions. Users and groups must already exist in its identity store, either by SCIM provisioning or manual creation, and a SAML assertion alone never removes anyone.

**The concept.** IAM Identity Center with an external IdP splits the job: SAML 2.0 authenticates the user, SCIM provisions and deprovisions identities.

**Why this is correct.** Identity Center is the AWS-recommended way to give a workforce single sign-on to many accounts. Choosing Okta as the external identity source over SAML 2.0 handles authentication. Because Identity Center does not create or remove users from SAML assertions, automatic provisioning through SCIM is what makes the HR-driven lifecycle work: a user disabled in Okta is deprovisioned in Identity Center. Per-account IAM SAML providers scale poorly, and Cognito is for application users, not workforce access to AWS accounts.

**How to reason it out**

1. Recognise a workforce, multi-account single sign-on need: IAM Identity Center.
2. Connect the existing directory as the identity source using SAML 2.0 for sign-in.
3. Separate authentication from lifecycle: SCIM pushes user and group changes.
4. Reject Cognito (application users) and per-account IAM SAML providers (no central control).

> **Exam tip:** SAML signs users in; SCIM creates and removes them. Identity Center needs both for an external IdP lifecycle.

</details>

📖 Learn this topic: [SAP-C03 Identity Security Architecture: Identity Center Federation, Cognito, EKS Pod Identity, Least Privilege, ABAC and Data Perimeters](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-identity-federation-least-privilege-data-perimeter/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 7

*Security, Compliance, and Governance*

**A company connected IAM Identity Center to Microsoft Entra ID as an external identity provider using SAML 2.0 and assigned an Entra ID group named Platform-Admins to a permission set in six accounts. Existing members sign in successfully. Engineers added to the Entra ID group this week are authenticated by Entra ID but then receive an error from Identity Center and see no accounts. What should a solutions architect do to fix this with the least ongoing effort?** Choose one.

- **a.** Reassign the permission set to the Platform-Admins group in each account so Identity Center refreshes its membership
- **b.** Add the engineers' email addresses as SAML attributes in the Entra ID enterprise application so they are matched at sign-in
- **c.** Enable automatic provisioning in Identity Center and configure Entra ID to provision users and groups through SCIM
- **d.** Create the new engineers manually as users in the Identity Center store and add them to a matching local group

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Reassigning the permission set does not create users. The group membership Identity Center knows about comes from its identity store, which is not being updated.
- **b** ❌ Attribute mappings change what the assertion carries, but Identity Center still needs a matching user in its identity store. Adding attributes does not create the users or their group membership.
- **c** ✅ The new engineers do not exist in the Identity Center identity store. SCIM provisioning creates them and their group membership from Entra ID automatically, so every future joiner works without manual steps.
- **d** ❌ Manually creating users would let these engineers in, but every future joiner and leaver would need the same manual work, which fails the least-ongoing-effort requirement.

**The concept.** With an external IdP, Identity Center authorises only users and groups that exist in its identity store; SCIM keeps that store in sync.

**Why this is correct.** Authentication at Entra ID succeeds, but Identity Center cannot match the incoming assertion to a user, because new joiners were never provisioned into its identity store. Identity Center has no just-in-time provisioning from SAML. Enabling SCIM automatic provisioning from Entra ID creates the users and their group memberships and removes them when they leave. Manual creation works once but adds effort for every change; re-assigning permission sets or adding SAML attributes does not create identities.

**How to reason it out**

1. Note the symptom: the IdP authenticates the user, Identity Center rejects them.
2. Recall that Identity Center needs a matching user in its identity store and does not create one from SAML.
3. Choose the mechanism that keeps users and groups in sync automatically: SCIM.
4. Discard one-off manual fixes when the constraint is least ongoing effort.

> **Exam tip:** No SCIM, no new users: Identity Center does not provision just in time from a SAML assertion.

</details>

📖 Learn this topic: [SAP-C03 Identity Security Architecture: Identity Center Federation, Cognito, EKS Pod Identity, Least Privilege, ABAC and Data Perimeters](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-identity-federation-least-privilege-data-perimeter/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 8

*Security, Compliance, and Governance*

**A company is building a new data platform on Amazon S3, Amazon EBS and Amazon RDS. The security policy requires that the company controls who can use the encryption keys, that the key material protecting the data changes every 180 days, and that data written before a change stays readable without any re-encryption jobs. Application code must not reference key versions. Which approach meets these requirements with the LEAST operational overhead?** Choose one.

- **a.** Use the AWS managed keys for each service, set their rotation period to 180 days, and restrict access to them with an IAM policy for each team
- **b.** Create customer managed keys with imported key material and run a scheduled Lambda function that imports new material on a 180-day cycle
- **c.** Create a new customer managed key on a 180-day cycle, repoint an alias to it, and re-encrypt the stored data under the new key with a batch job
- **d.** Create customer managed symmetric KMS keys, turn on automatic rotation with a 180-day rotation period, and configure each service to use them

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ AWS managed keys rotate every year on a schedule that cannot be changed, and their key policies cannot be edited, so the company controls neither the period nor who can use the keys.
- **b** ❌ Imported material can be rotated on demand, but the company must generate, protect and import the material itself and run the schedule, which is far more overhead than automatic rotation.
- **c** ❌ This is manual rotation. It breaks the requirement that earlier data stays readable without re-encryption jobs, and it adds key lifecycle work that automatic rotation removes.
- **d** ✅ Automatic rotation of a customer managed symmetric key accepts a custom period (90-2,560 days). The key ID stays the same, KMS keeps every earlier key material version, and decryption picks the right one, so nothing is re-encrypted and no code changes.

**The concept.** AWS KMS automatic key rotation creates new key material for a customer managed symmetric key on a schedule you choose, while keeping older material for decryption.

**Why this is correct.** Three requirements decide this: customer control of the key (key policy), a 180-day cadence, and no re-encryption. Customer managed symmetric keys with AWS_KMS origin support automatic rotation with a custom rotation period between 90 and 2,560 days. The KMS key keeps its ID and ARN, KMS retains all previous key material, and decrypt calls transparently use the version that encrypted the data. AWS managed keys rotate yearly with no option to change it, and imported material or new keys add work the policy does not ask for.

**How to reason it out**

1. List the requirements: customer-controlled key policy, 180-day rotation, no re-encryption, no code change.
2. Rule out AWS managed keys: fixed yearly rotation and a key policy you cannot edit.
3. Recall that automatic rotation on a customer managed symmetric key accepts a custom period from 90 to 2,560 days.
4. Remember that rotation keeps old material for decryption, so earlier data needs no re-encryption.

> **Exam tip:** Need a custom rotation cadence with zero re-encryption? Customer managed symmetric key + automatic rotation with RotationPeriodInDays.

</details>

📖 Learn this topic: [SAP-C03 Encryption and Key Management: KMS Keys and Rotation, ACM and Private CA, CloudHSM and Post-Quantum Cryptography](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-kms-encryption-key-management-cloudhsm-pqc/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 9

*Security, Compliance, and Governance*

**A company runs 60 accounts in AWS Organizations with all features enabled. A network account owns a transit gateway, and every workload account in the Workloads OU needs to attach its VPCs to it. The network team does not want to send and track individual invitations for each account, including accounts created later in that OU. What should a solutions architect do?** Choose one.

- **a.** Share the transit gateway through AWS RAM with each workload account ID and accept the invitations from each account
- **b.** Turn on sharing with AWS Organizations in AWS RAM, then share the transit gateway with the Workloads OU
- **c.** Deploy the transit gateway with CloudFormation StackSets into the Workloads OU using service-managed permissions
- **d.** Create a transit gateway peering attachment from a transit gateway in each workload account to the network account

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Sharing to individual account IDs works, but every account, including each new one, needs its own share entry and invitation, which is the work the team wants to avoid.
- **b** ✅ With trusted access for AWS RAM enabled, a share that targets an OU reaches every current and future account in it without invitations.
- **c** ❌ StackSets would create a separate transit gateway in each account, not share the network account's transit gateway.
- **d** ❌ Peering joins transit gateways; it would put a transit gateway in every account instead of letting accounts attach to the central one.

**The concept.** AWS RAM shares resources such as transit gateways; with sharing enabled for AWS Organizations, a share can target the organization or an OU.

**Why this is correct.** Enabling sharing with AWS Organizations (trusted access for AWS RAM, done once from the management account) lets a resource share name the organization or an OU as the principal. Accounts in that OU, including accounts added later, see the transit gateway without any invitation. Sharing per account ID forces invitations and per-account maintenance, while StackSets and peering create more transit gateways instead of sharing one.

**How to reason it out**

1. Identify the resource to reuse: one transit gateway owned by the network account.
2. Recall that AWS RAM shares it across accounts.
3. Pick the principal type that covers future accounts: an OU, which requires sharing with AWS Organizations.

> **Exam tip:** Share once with an OU (after enabling RAM's Organizations integration) and new accounts in that OU get the resource with no invitations.

</details>

📖 Learn this topic: [SAP-C03 Multi-Account Governance: Control Tower, SCPs and RCPs, Centralized Logging, Config Compliance and Patching](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-multi-account-governance-control-tower-scp-rcp/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 10

*Security, Compliance, and Governance*

**A healthcare company runs 20 AWS accounts in AWS Organizations with all features enabled. A new regulation requires the company to keep a record of every AWS API call in every account for 7 years. Today the security team reviews activity only in the CloudTrail console's Event history. The company wants the lowest storage cost and no custom code. What should a solutions architect do?** Choose one.

- **a.** Create an organization trail to an S3 bucket in a log archive account with a lifecycle rule to S3 Glacier Deep Archive
- **b.** Create a trail in each account that sends events to CloudWatch Logs and set the log group retention to 10 years
- **c.** Create a CloudTrail Lake event data store in the management account with a 7-year retention for the organization
- **d.** Schedule a Lambda function in each account that exports CloudTrail Event history to S3 Glacier Deep Archive each week

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ An organization trail records every account and Region into one bucket, and a lifecycle rule moves aging log files to the cheapest archive class without code (with an object-size filter if files under 128 KB must move too).
- **b** ❌ Per-account trails are more to manage, and keeping years of events in CloudWatch Logs costs far more than archived S3 objects.
- **c** ❌ CloudTrail Lake closed to new customers on 31 May 2026; a company that has only used Event history has no event data store to build on, so it cannot be the design for a new requirement.
- **d** ❌ This needs custom code in every account, and Event history only covers management events for the last 90 days, so gaps are likely.

**The concept.** CloudTrail Event history shows only the last 90 days of management events; long-term audit retention needs a trail that delivers log files to S3.

**Why this is correct.** An organization trail created from the management account (or a CloudTrail delegated administrator) logs every member account and Region into one S3 bucket, which normally sits in a dedicated log archive account. S3 Lifecycle rules then transition the log files to S3 Glacier Deep Archive, the lowest-cost storage class, and expire them after the retention period. One caveat: by default Lifecycle does not transition objects smaller than 128 KB, and many compressed CloudTrail files are that small, so the rule needs an object-size filter (ObjectSizeGreaterThan) to move them; each archived object also carries about 40 KB of billed overhead, so very small files can be cheaper left where they are until expiry. Exporting Event history needs code and misses data events; CloudWatch Logs retention is far more expensive for years of data; CloudTrail Lake is closed to new customers.

**How to reason it out**

1. Notice the 7-year requirement: Event history keeps only 90 days.
2. Pick a mechanism that covers all accounts without per-account setup: an organization trail.
3. Meet the cost constraint with S3 Lifecycle transitions to an archive storage class.
4. Rule out options that need code or a service closed to new customers.

> **Exam tip:** Long audit retention = organization trail to S3 in a log archive account + lifecycle to archive storage; Event history stops at 90 days.

</details>

📖 Learn this topic: [SAP-C03 Compliance Architecture: Data Residency, Audit Trails, Object Lock, AWS Artifact and Threat Modeling](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-compliance-data-residency-audit-trails/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 11

*Cost-Optimized Architecture Design*

**A company runs a steady fleet of Amazon EC2 instances across several instance families in us-east-1 and eu-west-1. Over the next three years it plans to move part of the fleet to Amazon ECS on AWS Fargate and some batch steps to AWS Lambda, and it may shift capacity between the two Regions. Finance wants a commitment-based discount that keeps applying through these changes. Which purchase option should a solutions architect recommend?** Choose one.

- **a.** Purchase 3-year Convertible Reserved Instances and exchange them as the fleet changes
- **b.** Purchase 3-year Standard Reserved Instances scoped to each Region for each family in use
- **c.** Purchase a 3-year Compute Savings Plan sized to the steady hourly compute spend
- **d.** Purchase 3-year EC2 Instance Savings Plans for each current instance family and Region

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Convertible Reserved Instances can be exchanged for other EC2 instance configurations, but they never apply to Fargate or Lambda usage.
- **b** ❌ Standard Reserved Instances are locked to an instance family and Region and do not cover Fargate or Lambda.
- **c** ✅ Compute Savings Plans apply across instance families, Regions and operating systems, and also to Fargate and Lambda usage, so the discount follows the workload as it moves.
- **d** ❌ EC2 Instance Savings Plans are tied to one instance family in one Region and do not apply to Fargate or Lambda, so the discount is lost as the fleet moves.

**The concept.** Compute Savings Plans trade a smaller discount for the widest flexibility: any EC2 family, size, Region, OS or tenancy, plus Fargate and Lambda.

**Why this is correct.** The stated plan moves usage across instance families, Regions and from EC2 to Fargate and Lambda. Only a Compute Savings Plan keeps applying across all of those changes. EC2 Instance Savings Plans and Reserved Instances give deeper or similar discounts but are bound to EC2 instance families and Regions, and none of them discount Fargate or Lambda.

**How to reason it out**

1. List the changes expected during the term: family, Region, and compute service.
2. Check which commitment covers Fargate and Lambda as well as EC2.
3. Choose the Compute Savings Plan and size it to the steady hourly spend.

> **Exam tip:** When usage will move between families, Regions or from EC2 to Fargate/Lambda, a Compute Savings Plan is the commitment that follows it.

</details>

📖 Learn this topic: [SAP-C03 Pricing Models: Savings Plans, Reserved and Spot Capacity, Graviton, Step Functions, Rightsizing and AI Cost Optimization](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-pricing-models-savings-plans-spot-ai-cost/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 12

*Cost-Optimized Architecture Design*

**A company runs a steady fleet of m7i instances in eu-west-1 for a 24/7 platform. Capacity planning shows the fleet will stay on the m7i family in that Region for at least three years, but instance sizes change often as services are split, and some instances run Windows while others run Linux. The company wants the largest commitment discount without having to exchange or modify reservations. What should a solutions architect recommend?** Choose one.

- **a.** Purchase 3-year zonal Standard Reserved Instances for each current m7i instance size
- **b.** Purchase 3-year Convertible Reserved Instances and exchange them after each resize
- **c.** Purchase a 3-year Compute Savings Plan sized to the m7i family's hourly spend in eu-west-1
- **d.** Purchase a 3-year EC2 Instance Savings Plan for the m7i instance family in eu-west-1

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Zonal Reserved Instances apply only to the exact instance type in one Availability Zone, so frequent size changes would leave reservations unused.
- **b** ❌ Convertible Reserved Instances discount less and need an exchange each time sizes change, which the company wants to avoid.
- **c** ❌ This works and needs no management, but a Compute Savings Plan discounts less than an EC2 Instance Savings Plan for a fleet that stays in one family and Region.
- **d** ✅ An EC2 Instance Savings Plan gives the deepest Savings Plan discount and applies across sizes, operating systems and tenancy within the committed family and Region.

**The concept.** EC2 Instance Savings Plans commit to one instance family in one Region and are flexible across size, OS and tenancy inside it, for a deeper discount than Compute Savings Plans.

**Why this is correct.** The fleet is fixed to m7i in eu-west-1 but varies by size and operating system. An EC2 Instance Savings Plan covers exactly that flexibility and gives a larger discount than a Compute Savings Plan, whose extra flexibility (other families, Regions, Fargate, Lambda) the company does not need. Zonal Reserved Instances do not follow size changes, and Convertible Reserved Instances require exchanges.

**How to reason it out**

1. Identify what stays fixed (family and Region) and what changes (size, OS).
2. Match the commitment whose flexibility covers only the changing dimensions.
3. Prefer the deeper discount when the extra flexibility is not needed.

> **Exam tip:** Fixed family and Region with changing sizes or OS: an EC2 Instance Savings Plan gives the deepest Savings Plan discount.

</details>

📖 Learn this topic: [SAP-C03 Pricing Models: Savings Plans, Reserved and Spot Capacity, Graviton, Step Functions, Rightsizing and AI Cost Optimization](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-pricing-models-savings-plans-spot-ai-cost/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 13

*Cost-Optimized Architecture Design*

**A media company stores 400 TB of product images in an Amazon S3 bucket in us-east-1. Web and mobile clients around the world download the images directly from public S3 object URLs, and data transfer out to the internet is now the largest line on the bill. The images change rarely. The company wants to cut data transfer cost and improve download latency with the least change to the clients. What should a solutions architect do?** Choose one.

- **a.** Turn on Requester Pays for the bucket so that the clients downloading the images pay the egress cost
- **b.** Serve the images through an Amazon CloudFront distribution that uses origin access control on the bucket
- **c.** Create replica buckets in three more Regions and serve them through an S3 Multi-Region Access Point
- **d.** Enable S3 Transfer Acceleration on the bucket and switch the image URLs to the accelerated bucket endpoint

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Requester Pays requires authenticated AWS requesters; anonymous web and mobile clients cannot be billed, so their requests would fail.
- **b** ✅ CloudFront serves repeat requests from edge caches, origin fetches from S3 to CloudFront are not charged as data transfer, and CloudFront's delivery rates are lower than S3 internet egress.
- **c** ❌ Replicas add storage, replication and inter-Region transfer, and Multi-Region Access Points add a data routing charge; nothing is cached, so egress is not reduced.
- **d** ❌ Transfer Acceleration speeds long-distance transfers to and from the bucket but adds a per-GB fee on top of normal data transfer, so the bill rises.

**The concept.** Putting CloudFront in front of an AWS origin moves delivery to the edge: cache hits never reach the origin, and transfer from AWS origins to CloudFront is free.

**Why this is correct.** The images are rarely changed and downloaded worldwide, which is exactly what an edge cache is for. With CloudFront in front of S3, cached requests never touch the bucket, S3-to-CloudFront transfer is not billed, and CloudFront's per-GB delivery pricing is below S3's internet egress. Transfer Acceleration and Multi-Region Access Points both add charges without caching, and Requester Pays cannot bill anonymous clients.

**How to reason it out**

1. Identify the cost driver: internet egress straight from S3.
2. Note the content is cacheable and global.
3. Choose an edge cache whose origin fetches are free.
4. Reject options that add per-GB fees without caching.

> **Exam tip:** Cacheable content served straight from S3 or EC2 to the internet should go through CloudFront: origin fetches are free and cache hits never reach the origin.

</details>

📖 Learn this topic: [SAP-C03 Data Transfer and Network Cost Optimization: CloudFront, VPC Endpoints, NAT, Transit Gateway and Replication](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-data-transfer-network-cost-optimization/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 14

*Resilience, Migration, and Business Continuity*

**A retailer plans to migrate 900 VMware virtual machines to AWS and has never used AWS migration services. Its only inventory is an RVTools export and a CMDB that application owners describe as out of date. Before the migration team can build move groups, it needs utilization data and evidence of which servers communicate with each other. What should a solutions architect recommend?** Choose one.

- **a.** Import the RVTools export into AWS Transform and build the move groups from that inventory data alone
- **b.** Deploy the Application Discovery Service Agentless Collector in vCenter to map the connections
- **c.** Deploy the AWS Transform discovery tool in vCenter to collect utilization and network connections
- **d.** Run AWS Compute Optimizer against the vCenter inventory to map connections between the servers

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ An RVTools export is a configuration snapshot: it carries no server-to-server network connections and no time-series utilization, so it cannot show which servers talk to each other.
- **b** ❌ Application Discovery Service is no longer open to new customers; AWS points new users to AWS Transform for the same discovery capability.
- **c** ✅ The AWS Transform discovery tool is deployed into the VMware environment and collects server inventory, performance data and server-to-server network connections, which AWS Transform uses for dependency mapping and wave planning.
- **d** ❌ Compute Optimizer analyzes resources already running in AWS for right-sizing; it does not discover on-premises servers or their network dependencies.

**The concept.** Migration discovery must capture both utilization and network connections, because move groups are built from observed dependencies, not from inventory lists.

**Why this is correct.** The deciding needs are utilization data plus evidence of which servers communicate, for a company new to AWS migration services. The AWS Transform discovery tool runs in the VMware environment and collects performance and network connection data that AWS Transform's planning uses. RVTools is a static configuration export without connection data. Compute Optimizer only analyzes AWS resources. The Agentless Collector of Application Discovery Service did collect connections, but that service is closed to new customers.

**How to reason it out**

1. List what the plan needs: inventory, utilization and server-to-server connections.
2. Check which source actually observes network connections rather than listing servers.
3. Rule out tools that only work on AWS resources or are closed to new customers.

> **Exam tip:** Move groups come from observed connections: collect network dependency data with the AWS Transform discovery tool, not from RVTools or a CMDB alone.

</details>

📖 Learn this topic: [SAP-C03 Migration Strategies: Discovery, Wave Planning, AWS Transform MGN, DMS, DataSync and Modernization](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-migration-strategies-mgn-dms-modernization/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 15

*Resilience, Migration, and Business Continuity*

**A company built its migration waves in AWS Transform from an RVTools export and interviews with application owners. After the first wave was cut over, an invoicing application on Amazon EC2 failed because it calls an on-premises licensing server that nobody had listed and that is blocked by a firewall rule allowing only the old subnet. The company wants to avoid similar failures in the remaining 14 waves. What should the solutions architect do?** Choose one.

- **a.** Launch MGN test instances for each wave and confirm that the instances pass their EC2 status checks
- **b.** Collect server-to-server network connection data with a discovery tool, then revise the wave plan
- **c.** Require each application owner to sign a dependency questionnaire before their application's wave is cut over
- **d.** Re-export the RVTools inventory weekly so that the data used for wave planning stays current

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Status checks confirm that an instance boots and is reachable; they do not exercise application calls to other servers, so missing dependencies still surface at cutover.
- **b** ✅ Observed network connections reveal dependencies that owners forget, such as the licensing call; feeding them into wave planning keeps dependent servers together or plans the needed connectivity.
- **c** ❌ Owner interviews are what missed the licensing server; a signed questionnaire repeats the same unreliable source rather than observing actual traffic.
- **d** ❌ A fresher RVTools export is still only a configuration inventory; it never shows which servers call which, so the hidden dependency would stay hidden.

**The concept.** Dependency mapping should rest on observed network connections; inventories and interviews miss undocumented calls.

**Why this is correct.** The failure came from a dependency nobody documented. Only data that observes server-to-server connections over time (from a discovery tool such as the AWS Transform discovery tool, or a third-party tool's network data imported into AWS Transform) exposes such calls before cutover. Refreshing RVTools adds no connection data, boot-level status checks don't exercise application traffic, and another questionnaire relies on the same memory that already failed.

**How to reason it out**

1. Identify the root cause: a dependency missing from the planning data.
2. Ask which data source would have shown it: observed network connections.
3. Prefer fixing the planning input over adding checks that cannot see application traffic.

> **Exam tip:** Undocumented dependencies are found by watching the network, not by asking owners or re-exporting inventories.

</details>

📖 Learn this topic: [SAP-C03 Migration Strategies: Discovery, Wave Planning, AWS Transform MGN, DMS, DataSync and Modernization](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-migration-strategies-mgn-dms-modernization/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 16

*Resilience, Migration, and Business Continuity*

**A company runs an internal HR reporting application on Amazon EC2 with an Amazon RDS for PostgreSQL database in eu-west-1. The business impact analysis states that if the Region becomes unavailable, the application can be restored within 24 hours and can lose up to 24 hours of data. Leadership wants a second-Region recovery capability at the lowest possible ongoing cost. Which approach should a solutions architect recommend?** Choose one.

- **a.** Copy daily EC2 and RDS backups to a second Region and rebuild the stack there from infrastructure as code
- **b.** Run a scaled-down copy of the full stack in a second Region with a cross-Region RDS read replica
- **c.** Run a cross-Region RDS read replica and keep a stopped copy of the application tier in a second Region
- **d.** Replicate the EC2 instances and the database server continuously to a second Region with block-level replication

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Backup and restore keeps nothing running in the recovery Region: daily backup copies meet a 24-hour RPO and a scripted rebuild fits a 24-hour RTO, at the lowest steady-state cost.
- **b** ❌ Warm standby keeps compute and a database running all the time; it recovers in minutes but costs far more than 24-hour targets require.
- **c** ❌ This pilot light design gives an RPO of seconds and an RTO of tens of minutes, but the replica runs and is billed continuously, which the 24-hour targets do not justify.
- **d** ❌ Continuous block-level replication gives an RPO of seconds and pays for replication servers and staging storage around the clock, more than a 24-hour RPO needs.

**The concept.** The four DR strategies trade cost against RTO and RPO: backup and restore (hours), pilot light (tens of minutes), warm standby (minutes) and multi-site active/active (near zero).

**Why this is correct.** With RTO and RPO both at 24 hours, the cheapest strategy that meets them wins. Backup and restore keeps only backup copies in the recovery Region; daily copies bound data loss to a day and an infrastructure-as-code rebuild restores service within hours. Pilot light, warm standby and continuous replication all meet the targets too, but each pays for running or replicating resources every day.

**How to reason it out**

1. Read the RTO and RPO: both are 24 hours.
2. List what each strategy keeps running in the recovery Region.
3. Pick the cheapest strategy whose recovery time and data loss fit inside the targets.

> **Exam tip:** Loose RTO and RPO measured in hours with lowest cost: backup and restore to a second Region.

</details>

📖 Learn this topic: [SAP-C03 Disaster Recovery Architectures: Elastic Disaster Recovery, ARC, Resilience Hub and Multi-Region Failover](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-disaster-recovery-drs-arc-resilience-hub/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 17

*Operational Excellence and Automation*

**A company has 300 member accounts in AWS Organizations and creates about 15 new accounts each month. A baseline CloudFormation template that creates an audit IAM role and an Amazon EventBridge rule must be present in every member account in two Regions, including accounts created later. The platform team does not want to create or maintain deployment roles in each account. Which solution meets these requirements with the LEAST operational overhead?** Choose one.

- **a.** Create a StackSet with service-managed permissions that targets the organization root and has automatic deployment turned on
- **b.** Bootstrap each account for the AWS CDK and run cdk deploy against each new account from a scheduled pipeline job
- **c.** Create one stack in the management account that contains a nested stack for each member account and Region in the organization
- **d.** Create a StackSet with self-managed permissions and have the account vending process create the execution role in each new account

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Service-managed StackSets create the cross-account roles for you, and automatic deployment adds the stack to accounts that join the targeted OUs later.
- **b** ❌ This works only after each new account is bootstrapped and added to the pipeline, which is the per-account upkeep the team wants to avoid.
- **c** ❌ Nested stacks deploy into the same account and Region as their parent stack; they cannot place resources in other accounts.
- **d** ❌ Self-managed StackSets require the administration and execution roles in every account, and new accounts must still be added to the StackSet by hand or by script.

**The concept.** Service-managed StackSets with automatic deployment keep an organization-wide baseline in every current and future member account.

**Why this is correct.** Two requirements decide it: future accounts must receive the baseline automatically, and no per-account deployment roles should be maintained. Service-managed permissions use Organizations trusted access, so CloudFormation creates the roles it needs; automatic deployment deploys stack instances when an account joins a targeted OU. Self-managed StackSets need roles in every account, nested stacks cannot cross accounts, and per-account CDK deployments need bootstrapping and pipeline changes for every new account.

**How to reason it out**

1. List the requirements: every member account, two Regions, future accounts included, no per-account roles.
2. Pick the multi-account deployment mechanism: CloudFormation StackSets.
3. Choose the permission model that needs no roles in each account: service-managed.
4. Turn on automatic deployment so accounts added later receive the stack.

> **Exam tip:** Org-wide baseline for current and future accounts: service-managed StackSet + automatic deployment, targeting OUs or the root.

</details>

📖 Learn this topic: [SAP-C03 Infrastructure as Code: CloudFormation, CDK, Policy as Code and StackSets](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-infrastructure-as-code-cloudformation-cdk-stacksets/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 18

*Operational Excellence and Automation*

**A company deploys a security baseline with a CloudFormation StackSet that uses service-managed permissions. The StackSet targets the organization root in three Regions, and the operation shows SUCCEEDED. An auditor reports that the baseline resources exist in every member account but are missing from the organization's management account. What should a solutions architect do to bring the management account into compliance?** Choose one.

- **a.** Register the management account as a delegated administrator for StackSets and deploy the baseline again from it
- **b.** Add the management account ID to the baseline StackSet's targets with the UNION account filter type and deploy it again in the three Regions
- **c.** Disable and re-enable trusted access for StackSets, then deploy the baseline StackSet to the root in the three Regions
- **d.** Deploy the baseline template to the management account as separate stacks, or with a self-managed StackSet, in the three Regions

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A delegated administrator must be a member account, and delegation changes who can manage StackSets, not which accounts receive stacks.
- **b** ❌ Account filters choose accounts within the organization's targets, but CloudFormation still skips the management account for service-managed StackSets.
- **c** ❌ Trusted access is already working, as the member accounts show; it does not change the rule that the management account is excluded.
- **d** ✅ Service-managed StackSets never deploy stack instances to the management account, even when the root is targeted, so it needs its own deployment.

**The concept.** CloudFormation does not deploy service-managed StackSet instances to the organization's management account.

**Why this is correct.** The behaviour is by design: with service-managed permissions, CloudFormation doesn't deploy stacks to the management account even if it belongs to a targeted OU or the root. The management account therefore needs its own stacks (or a self-managed StackSet whose roles you create). Account filters, re-enabling trusted access or delegated administration do not change that exclusion.

**How to reason it out**

1. Note what succeeded: every member account received the stack.
2. Recall that service-managed StackSets exclude the management account by design.
3. Deploy the template to the management account through a mechanism that does not rely on service-managed targeting.
4. Reject options that only change targeting filters or administration rights.

> **Exam tip:** Service-managed StackSets skip the management account; deploy to it separately.

</details>

📖 Learn this topic: [SAP-C03 Infrastructure as Code: CloudFormation, CDK, Policy as Code and StackSets](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-infrastructure-as-code-cloudformation-cdk-stacksets/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 19

*Operational Excellence and Automation*

**A company runs AWS CodePipeline in a central tooling account and deploys AWS CloudFormation stacks into separate test and production accounts. The pipeline must stay in the tooling account. On the first run, the deploy action in the test account fails because it cannot read the input artifact. The artifact bucket policy already grants the test account access, and the artifact store uses the default encryption. What should a solutions architect change?** Choose one.

- **a.** Edit the key policy of the AWS managed aws/s3 key on the artifact store to grant the deploy roles in the test and production accounts
- **b.** Create separate pipelines in the test and production accounts that read the source repository directly instead of the tooling account
- **c.** Encrypt the artifact store with a customer managed KMS key whose key policy grants the test and production account roles
- **d.** Grant s3:GetObject and s3:ListBucket on the artifact store bucket to the deploy role that the action assumes in the test account

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ AWS managed keys have fixed key policies that cannot be edited and cannot be used by other accounts.
- **b** ❌ This works around the error but breaks the stated requirement that the pipeline stay in the tooling account.
- **c** ✅ Cross-account actions need to decrypt artifacts, and only a customer managed key can have a key policy that grants other accounts.
- **d** ❌ S3 access is already granted; the objects remain encrypted with a key the test account cannot use, so reads still fail.

**The concept.** Cross-account CodePipeline actions read artifacts that are encrypted in the pipeline account, so the artifact store must use a customer managed KMS key shared with the target accounts.

**Why this is correct.** The default artifact encryption uses the AWS managed aws/s3 key. Its key policy cannot be changed and cannot grant other accounts, so a role in the test account can never decrypt the artifact no matter what the bucket policy allows. AWS documents the fix: create a customer managed key in the pipeline's Region, grant the pipeline service role and the other accounts in its key policy, and set it as the artifact store's encryption key. Adding S3 permissions alone leaves the decryption problem, and splitting the pipeline breaks the requirement.

**How to reason it out**

1. Note that S3 access is already granted, so the failure is about encryption.
2. Recall that AWS managed keys cannot be shared across accounts.
3. Switch the artifact store to a customer managed key and grant the target accounts in its key policy.

> **Exam tip:** Cross-account pipeline = customer managed KMS key on the artifact store, shared through its key policy.

</details>

📖 Learn this topic: [SAP-C03 CI/CD and DevSecOps Pipelines: CodePipeline V2, Cross-Account Promotion, Scanning, Signing, Bedrock Evaluations and Rollback](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-cicd-devsecops-pipelines-deployment-strategies/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

## Question 20

*Operational Excellence and Automation*

**A company is building 30 new Java and Python microservices on Amazon ECS on AWS Fargate. The platform team wants one vendor-neutral way to emit traces, metrics and correlated logs from every service, so that the same telemetry can go to Amazon CloudWatch today and to a third-party backend later. The team also wants instrumentation that AWS continues to develop. Which approach should a solutions architect recommend?** Choose one.

- **a.** Instrument the services with the AWS Distro for OpenTelemetry SDKs and export over OTLP to a collector sidecar
- **b.** Instrument the services with the AWS X-Ray SDKs and run the X-Ray daemon as a sidecar container in each task
- **c.** Add the CloudWatch embedded metric format libraries to each service and record traces with the X-Ray SDKs
- **d.** Turn on AWS X-Ray active tracing on the Application Load Balancer and add the CloudWatch agent to each task definition

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ ADOT/OpenTelemetry is the vendor-neutral standard AWS now recommends; a collector (or the CloudWatch agent) can export the same OTLP data to CloudWatch, X-Ray and other backends.
- **b** ❌ The X-Ray SDKs and daemon entered maintenance mode on 25 February 2026 (security fixes only) and are X-Ray specific, so they fail both the vendor-neutral and the continued-development requirements.
- **c** ❌ EMF only covers metrics written through logs, and pairing it with the X-Ray SDKs keeps the AWS-specific, maintenance-mode tracing path.
- **d** ❌ An Application Load Balancer adds a trace ID header but does not send trace data to X-Ray, and the agent alone does not instrument the application code.

**The concept.** OpenTelemetry (through ADOT or upstream SDKs) is the standardized instrumentation path for metrics, logs and traces on AWS.

**Why this is correct.** The requirements are vendor neutrality and a path AWS keeps investing in. AWS now recommends OpenTelemetry SDKs or ADOT for new and existing applications, with an OpenTelemetry collector or the CloudWatch agent replacing the X-Ray daemon. The X-Ray SDK options are tied to one backend and are in maintenance mode. Load balancers do not emit trace segments, so turning on tracing there does not instrument the services.

**How to reason it out**

1. List the requirements: one standard for traces, metrics and logs; portable to other backends; actively developed.
2. Recall that X-Ray SDKs and the X-Ray daemon are in maintenance mode and AWS recommends OpenTelemetry.
3. Choose ADOT/OpenTelemetry SDKs with an OTLP collector that can fan out to several destinations.
4. Reject options that rely on X-Ray-specific libraries or on infrastructure that does not instrument code.

> **Exam tip:** New instrumentation on AWS = OpenTelemetry (ADOT) + a collector or the CloudWatch agent; X-Ray SDKs are maintenance-only.

</details>

📖 Learn this topic: [SAP-C03 Observability and Monitoring: OpenTelemetry, Container Insights, Cross-Account Logs, Alarms, AI Metrics, RUM and SLOs](https://www.savemycert.com/revision/aws-solutions-architect-professional/sap-c03-observability-opentelemetry-slo-ai-monitoring/?utm_source=github&utm_medium=readme&utm_campaign=sap-c03-study-guide)

---

[← Back to the SAP-C03 study guide](README.md)
