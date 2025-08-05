Here are things we learned while working on Hydrogen for the first time.

## Shopify

### Obsolete data being rendered

After updating data in Shopify, we might still see the old data in our development environment. This is because Hydrogen caches data loaded from the Storefront API. To clear the cache, rerun `npm run dev`. If the data is still incorrect, it's not a cache issue.

## Typescript

### Regenerating types after updating GraphQL queries

After updating GraphQL queries, there may be type errors in the files despite the code being correct. This is because Shopify dynamically generates types for the Storefront API based on the defined queries. We need to run `npm run codegen` to update the types. Alternatively, we can also rerun `npm run dev` which will regenerate the types as part of its commands.