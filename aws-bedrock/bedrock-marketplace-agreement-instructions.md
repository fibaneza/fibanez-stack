# Activate an Amazon Bedrock model agreement

This guide explains how to check for an AWS Marketplace offer and create
the model agreement for Claude Sonnet 5.5 in Amazon Bedrock.

## Prerequisites

-   AWS CLI version **2.27.42 or later**.
-   Credentials for the AWS account that will use the model.
-   Permissions to list model agreement offers and create a foundation
    model agreement.
-   The model's commercial and legal terms have been reviewed and
    accepted by an authorised person.

Check your CLI version:

``` bash
aws --version
```

Set the model ID and AWS Region:

``` bash
MODEL_ID="anthropic.claude-sonnet-5-5"
AWS_REGION="ap-southeast-2"
```

> Use the exact model ID returned by the Bedrock model catalog for your
> account and Region. The commands below use
> `anthropic.claude-sonnet-5-5` as the example.

## 1. List the available agreement offers

Run:

``` bash
aws bedrock list-foundation-model-agreement-offers \
  --model-id "$MODEL_ID" \
  --offer-type ALL \
  --region "$AWS_REGION"
```

`--offer-type ALL` requests both public and private offers. The response
includes an `offers` array. Each offer can include:

-   `offerId`: the offer identifier.
-   `offerToken`: the token required to create the agreement.
-   `termDetails`: pricing, legal, support and validity terms.

If the response contains one or more offers:

1.  Review the applicable pricing and legal terms.
2.  Identify the offer you intend to accept.
3.  Copy its `offerToken` securely. Treat the token as sensitive
    operational data and do not publish it in tickets, source control or
    chat.

If `offers` is empty, check that the model ID and Region are correct,
update the AWS CLI if necessary, and consult AWS Support if the offer
still is not returned.

## 2. Create the foundation model agreement

After reviewing and approving the terms, create the agreement using the
`offerToken` from the chosen offer:

``` bash
aws bedrock create-foundation-model-agreement \
  --model-id "$MODEL_ID" \
  --offer-token "YOUR_OFFER_TOKEN" \
  --region "$AWS_REGION"
```

Replace `YOUR_OFFER_TOKEN` with the exact token returned by the previous
command. Do not use the placeholder literally.

This command requests the model agreement for the account. Run it only
when you are authorised to accept the displayed offer and its terms.

## 3. Verify model availability

Check the agreement status:

``` bash
aws bedrock get-foundation-model-availability \
  --model-id "$MODEL_ID" \
  --region "$AWS_REGION"
```

For an active agreement, the expected field is:

``` json
{
  "agreementAvailability": {
    "status": "AVAILABLE"
  }
}
```

Other status values include:

-   `PENDING`: AWS is still setting up the agreement.
-   `NOT_AVAILABLE`: an agreement has not been established.
-   `ERROR`: the agreement could not be completed; inspect the returned
    error details.

The other availability fields, such as `authorizationStatus`,
`entitlementAvailability` and `regionAvailability`, should also be
checked.

## Troubleshooting

-   **Access denied:** check IAM permissions, permissions boundaries,
    session policies and AWS Organizations SCPs.
-   **No offers returned:** verify the model ID, Region and AWS CLI
    version. If these are correct, contact AWS Support.
-   **Agreement creation fails:** inspect the full error response and
    confirm that the offer is valid and that the account is eligible to
    accept it.
-   **Agreement remains pending:** wait and check again. If it does not
    progress, contact AWS Support.

## AWS documentation

-   [Request access to models in Amazon
    Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html)
-   [AWS CLI:
    list-foundation-model-agreement-offers](https://docs.aws.amazon.com/cli/latest/reference/bedrock/list-foundation-model-agreement-offers.html)
-   [AWS CLI:
    create-foundation-model-agreement](https://docs.aws.amazon.com/cli/latest/reference/bedrock/create-foundation-model-agreement.html)
-   [AWS CLI:
    get-foundation-model-availability](https://docs.aws.amazon.com/cli/latest/reference/bedrock/get-foundation-model-availability.html)
