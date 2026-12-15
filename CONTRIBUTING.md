# Working on the banking demo

Use fictional accounts and a clean working directory. Never attach saved account files or real statements to an issue. Run the commands under **Run the tests** in the README before opening a pull request.

## When changing balances

1. Add a test exercising the intended operation and one that rejects an invalid request.
2. For a rejected transfer check both balances, the transaction history and the daily limit.
3. For an accepted transfer check both account histories and the total balance.
4. Check Java 11, 17 and 21 CI results. Report the JDK and reproduction steps for failures.

## Release checklist

Run the desktop app with fresh demo data. Exercise account creation, transfer, CSV export and a restart. Test old saved data only on a disposable copy if the serialized model changes. Explain compatibility, known limits and migration steps in the release notes. Tag the tested commit. Exclude saved state, generated CSVs, IDE files and local credentials from any package.
