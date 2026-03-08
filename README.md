# n11 Load Test

Apache JMeter load test for n11.com.

## Test Scenarios

1. **Homepage Load** - GET `https://www.n11.com/` with response code 200 assertion
2. **Search** - Search for "laptop" keyword via query parameter
3. **Search Results** - Verify search results page loads with response code 200

## Parameters

- **Threads:** 1 user
- **Assertions:** Response code 200, response time < 5000ms
- **Reporting:** JMeter HTML report

## Running

```bash
# Via Maven
mvn clean verify

# Via JMeter GUI
# Open src/test/jmeter/n11_search_load_test.jmx in JMeter
```

## Reports

After running via Maven, HTML reports are generated under `target/jmeter/reports/`.
