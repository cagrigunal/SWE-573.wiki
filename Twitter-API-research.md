
### Get a developer account
- It takes more than a week to get approval from Twitter.

-With post request from your program with the below parameters, you can constantly watch the tweets you would like to record or follow.

Standard streaming API request parameters

delimited

stall_warnings

filter_level

language

follow

track

locations

count

To do So with Python
1. Generate Twitter credentials
2. Create the StreamListener class using tweepy
3. Save tweets into an SQL database



Below code streams tweets using tweepy library


``consumer_key = "xxxxxx" ``
``consumer_secret = "xxxxxx"``
``access_token = "xxxxxx"``
``access_token_secret = "xxxxxx"``

``class StdOutListener(StreamListener):``
  ``  """ A listener handles tweets that are received from the stream.``
   `` This is a basic listener that just prints received tweets to stdout.``
  ``  """ ``
   `` def on_status(self, status):``
    ``    text = '' ``
      ``  # Try for extended text of an original tweet, if RT'd (REST API)``
      ``  try: text = status.retweeted_status['full_text'] ``
      ``  except: ``
      ``      # Try for extended text of an original tweet (streamer)``
      ``      try: text = status.extended_tweet['full_text']``
      ``      except:``
      ``          # Try for extended text of an original tweet (REST API)``
      ``          try: text = status.full_text``
      ``          except:``
      ``              # Try for basic text of original tweet if RT'd ``
      ``              try: text = status.retweeted_status['text']``
      ``             except:``
      ``                 # Try for basic text of an original tweet``
      ``                  try: text = status.text``
      ``                  except: ``
      ``                      # Nothing left to check for``
      ``                      text = ''``
        
        
      ``  if(status.lang!='de'):``
           `` #print(status.lang)``
            
           `` t = Tweet(tweet_text=status.text, pub_date=timezone.now())``
           `` t.save()``
       
       `` return True``

   `` def on_error(self, status_code):``
     ``   if status_code == 420:``
         ``   return False``


 l = StdOutListener()
    auth = OAuthHandler(consumer_key, consumer_secret)
    auth.set_access_token(access_token, access_token_secret)
    stream = Stream(auth, l, tweet_mode='extended')
   
    stream.filter(track=['asels'], is_async=True)



