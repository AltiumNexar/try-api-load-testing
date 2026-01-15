# try-api-load-testing
Script samples for API load testing

## Getting started
The included API load testing scripts use [Artillery CLI] (https://www.artillery.io/docs/get-started/load-testing).

To download and set up Artillery CLI, and optionally configure cloud reporting, follow [these steps] (https://www.artillery.io/docs/get-started/get-artillery).

## Content
The scripts included are YAML files (`.yml` extension). They contain examples for `fusion-gateway` (Platform / A365) and `nexar-gateway`. The queries used for the latter are Supply API related (supported in Nexar).

## How it works

1. Get a token

Get an API token from a valid portal (depending on which environment you would like to run load testing in: Dev, Uat or Prod).

2. Update `<TOKEN>` in the script

Open your chosen script (or create a copy) and update the `<TOKEN>` value according to step 1.

3. Confirm or change `target`

In your script, make sure you have the right API URL (depending on which environment is being load tested)

4. Confirm or change the queries to use

Feel free to use more complex queries in your load testing. Bear in mind that Platform Gateway (`fusion-gateway`) does not support Supply queries. Before prodeeding with load testing, it is recommended to test the query manually (in your favourit GraphQL playground) and make sure it works using `<TOKEN>` against `target`.

5. Optionally tweak the scenario steps

Feel free to change duration, arrival frequency, ramp up / down Virtual User (VU) values and any other parameters in your load testing scenario to suit your needs.

6. Run load testing

In command line, execute the following command from the folder containing the load testing script which you would like to run:
```
artillery run <SCRIPT>.yml
```

7. Keep an eye on what is happening 

Artillery will display useful information in console. If you have access to other analytics (DataDog or AWS), you can keep an eye on performance (during ramping up, peak and ramping down).







The queries executed 