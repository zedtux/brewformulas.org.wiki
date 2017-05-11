# Fix or add description fetching strategy

This is the heart of Brewformulas.org: Fetching automatically a formula description, from the formula homepage.

## Strategies

Most of the time, you want to parse the text (only) in order to find the description, and in the worst case you have to build a dedicated strategy for a specific case.

Brewformulas.org is using 2 kinds of [strategies](https://github.com/zedtux/brewformulas.org/tree/master/app/models/software_description_fetchers):

 - [The generic text extract strategy (Default)](https://github.com/zedtux/brewformulas.org/blob/master/app/models/software_description_fetchers/strategies/default.rb)
 - Per domain strategies, like [the Github strategy](https://github.com/zedtux/brewformulas.org/blob/master/app/models/software_description_fetchers/strategies/github.rb).

### Default

[The default strategy is using a regular expression](https://github.com/zedtux/brewformulas.org/blob/master/app/models/software_description_fetchers/strategies/default.rb#L32) in order to search for a description.

This regex is looking for a series of words that we use usually in order to describe something.

This strategy is possible thanks to [a Cucumber feature file](https://github.com/zedtux/brewformulas.org/blob/master/features/fetch_formula_description.feature) where different use cases are used in order to test the regex.

If you'd like to cover more description with the default strategy, you want to update the feature file with your case, and then update the regex until all are passing.

In order to add your case in the feature file, you'll need to dump the formula homepage HTML as a fixture file. To do so, I wrote the Rake task `rake brewformulas:dump_homepage[<formula name from DB]`.
This task will load the record from the DB, take the homepage URL, fetch it, and save it in the `features/fixtures/webmock/<formula_name>` path.
Finally, thanks to [WebMock](https://github.com/bblimke/webmock), Cucumber will call the URL, and the fixture will be returned.

### Github strategy

The Github strategy is using an Xpath in order to fetch the description.

The pro is that it is very efficient, the con is that when Github release an update of the page HTML semantic, then this strategy fail.