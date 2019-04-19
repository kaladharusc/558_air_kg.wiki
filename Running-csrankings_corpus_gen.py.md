### Steps to Run csrankings_corpus_gen.py

1. Install Splash using Docker 
```docker pull scrapinghub/splash```
2. Run the docker container using the following syntax
```$ docker run -p 5023:5023 -p 8050:8050 -p 8051:8051 scrapinghub/splash```
3. Add the following to the end of the settings.py file
##### SPLASH SETTINGS
```
SPLASH_URL = 'http://localhost:8050'
DOWNLOADER_MIDDLEWARES = {
    'scrapy_splash.SplashCookiesMiddleware': 723,
    'scrapy_splash.SplashMiddleware': 725,
    'scrapy.downloadermiddlewares.httpcompression.HttpCompressionMiddleware': 810,
}
SPIDER_MIDDLEWARES = {
    'scrapy_splash.SplashDeduplicateArgsMiddleware': 100,
}
DUPEFILTER_CLASS = 'scrapy_splash.SplashAwareDupeFilter'

``` 
4. Run the spider using the following syntax
```scrapy crawl csrankings_corpus_gen```
Make sure the current working directory is ```scraping/vishal/stanford_scraper```