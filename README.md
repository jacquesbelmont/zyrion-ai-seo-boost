# Zyrion AI & SEO Boost | WordPress Technical SEO

**WordPress extension for news sitemaps, IndexNow and Yoast-compatible structured data.**

![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?logo=wordpress&logoColor=white)

## Overview

Built for zyrionbrazil.com, this plugin complements Yoast SEO without deliberately duplicating its schema graph. It explores technical SEO for news publishing and AI crawler accessibility.

## Capabilities

| Feature | Implementation |
|---|---|
| Robots directives | Adds AI crawler directives and sitemap references |
| Organization schema | Uses the Yoast `wpseo_schema_organization` filter to enrich the existing entity |
| News sitemap | Generates `/news-sitemap.xml` for recent posts |
| IndexNow | Serves verification and sends publication notifications |

Crawler permissions should be an explicit publisher decision. Sitemaps and notifications do not guarantee search rankings, inclusion in Google News or AI citations.

## Installation

1. Review `zyrion-ai-seo-boost.php` and configure it for your own authorized site.
2. Copy the plugin into `wp-content/plugins/`.
3. Activate it in WordPress and ensure Yoast SEO is available for the schema filter.
4. Verify the output in a staging environment before enabling it on a live site.

## Configuration

`ZYRION_SITE_NAME`, `ZYRION_SITE_URL`, `ZYRION_LOGO_URL`, `ZYRION_EDITORIAL_POLICY_URL` and `ZYRION_INDEXNOW_KEY` are documented configuration constants. Do not publish a private credential or claim editorial policies at nonexistent URLs.

## Roadmap and maintenance

See [CHANGELOG.md](CHANGELOG.md) for version history. Future work includes correction policy metadata, article schema refinements and editorial attribution. Search platform and Yoast behavior can change; verify compatibility before deployment.

## License

No repository license was confirmed. WordPress/Yoast dependency and distribution requirements must be reviewed before assigning a license.

[Author: Jacques Belmont](https://github.com/jacquesbelmont)
