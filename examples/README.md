# Reproducible comparison

```bash
docker compose config
node scripts/verify-results.mjs --input results/matrix/java-25-editorial-latest.json --require-editorial true
```

Expected: Compose configuration is valid and the committed CSV/Markdown result set passes its consistency checks. Run [`scripts/run-lab.sh`](../scripts/run-lab.sh) for a fresh PostgreSQL/Prisma/JDBC matrix; requirements and cleanup are in the main README.
