# Contributing

Thanks for helping improve **All Top AI Providers**. Contributions should keep the provider list useful, accurate, and easy to compare.

## Add or update a provider

1. Fork the repository and create a branch for your change.
2. Open `README.md` and add a new provider entry at the **bottom of the provider directory**. Keep the existing headings and fields:

   ```markdown
   ### Provider name

   - **Description:** What the provider offers.
   - **Homepage:** [provider.example](https://provider.example/)
   - **Docs:** [API documentation](https://provider.example/docs)
   - **API base URL:** `https://api.provider.example/v1` (or explain if it is deployment- or region-specific)
   - **Models:** A few examples and a link to the current official model catalog.
   ```

3. Use official provider links for the homepage, docs, endpoint, and model catalog. Verify endpoint details and avoid guessing. If there is no single base URL, explain what makes it deployment-specific.
4. Keep model names current and clearly distinguish examples from an exhaustive list.
5. Commit your change on your branch.
6. Open a pull request describing what you added or corrected, and include links to the official sources you checked.
7. Wait for maintainer approval and requested changes before considering the contribution accepted.

Please keep pull requests focused on the provider directory or its directly related documentation. Do not include API keys, private account information, or other secrets.
