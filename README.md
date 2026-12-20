# Global Tech Layoffs — SQL Data Cleaning

End-to-end MySQL cleaning pipeline that prepares global tech layoff data for analysis — staging, de-duplication, standardisation and date fixes.

**Skills demonstrated:** MySQL · window functions (`ROW_NUMBER()`) · data quality checks · categorical standardisation · date handling

## Steps
1) **Create staging table** to keep raw data separate  
2) **De-duplicate** using `ROW_NUMBER()` over key fields  
3) **Standardise categories** (e.g., unify `Crypto` variants; trim `United States.` → `United States`)  
4) **Fix dates** with `STR_TO_DATE` then convert column type to `DATE`  
5) **Remove unusable rows** where both `total_laid_off` and `percentage_laid_off` are null

See the full script in `sql/world_layoff_project.sql`.

## How to run
- Environment: MySQL or compatible
- Create schema `world_layoff` and import raw `layoffs` table
- Execute the script in order

## Skills Demonstrated
Data quality checks, window functions, controlled deletes, categorical standardisation, date handling.

## Files
- `sql/world_layoff_project.sql`
