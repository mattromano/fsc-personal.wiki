# Debug Views

Here you can find queries used to test and check data. Most of these are built into custom dbt tests in the Datascience Repo

## Impressions Freshness - `datascience.twitter.debug_impressions_freshness`

This query checks for the frequency and freshness of our impressions pipeline. It will show at an `tweet_id` level the hours since the tweet was created, hours since the impressions were last updated, and the total number of updates this tweet has received so far. It is filtered for tweets with a `created_at` date within the last 48 hours as after 48 hours we no longer bring in impressions. You can adjust the `hours_since_last_update > 3` to expand the search results. The view associated with this query can be found here: `datascience.twitter.debug_impressions_freshness`, this is best viewed at a twitter `id` level.

### View Definition:

| ID                 | CREATED_AT           | LAST_INSERT                  | HOURS_BETWEEN_CREATED_AT_AND_LAST_INSERT | HOURS_SINCE_CREATED_AT | HOURS_SINCE_LAST_UPDATE | NUM_UPDATES |
|---------------------|----------------------|------------------------------|------------------------------------------|-------------------------|-------------------------|-------------|
| 1861720427657105905 | 2024-11-27 10:35:13 | 2024-11-27 17:06:59.948 +0000 | 6.529444                                 | 8.943056               | 2.413612               | 3           |
| 1861389786268758175 | 2024-11-26 12:41:22 | 2024-11-27 17:06:59.948 +0000 | 28.426944                                | 30.840556              | 2.413612               | 15          |​⬤
```sql
WITH impressions_freshness AS (

    SELECT
        i.id,
        i.created_at,
        MAX(
            i._inserted_timestamp
        ) AS last_insert,
        TIMEDIFF(seconds, MIN(i.created_at), MAX(i._inserted_timestamp)) / 3600 AS hours_between_created_at_and_last_insert,
        TIMEDIFF(seconds, MIN(i.created_at), SYSDATE()) / 3600 AS hours_since_created_at,
        hours_since_created_at - hours_between_created_at_and_last_insert AS hours_since_last_update,
        COUNT(*) AS num_updates
    FROM
        {{ ref('silver__twitter_impressions') }}
        i
        INNER JOIN {{ ref('twitter__ez_tweets') }}
        t
        ON i.id = t.id
    WHERE
        t.tweet_type = 'Dashboard'
        AND t.platform = 'Flipside'
        AND t._inserted_timestamp <= SYSDATE() - INTERVAL '1 hour'
        AND i.id NOT IN (
            SELECT
                id
            FROM
                {{ ref('bronze__twitter_impression_errors') }}
        )
    GROUP BY
        i.id,
        i.created_at
)
SELECT
    *
FROM
    impressions_freshness
```
## Missing Tweets - `datascience.twitter.debug_missing_tweets`

This view will look across all silver tweet tables + the `ez_tweets` table and show where certain tweets are located and their different types + platforms across the sources. Using either `conversation_id` or `id`, we can check if we first at least have the tweet/thread in any of our tables, and see how it has been classified across the various tables. The EZ table source will be what is actually taken into account in the final KPI dashboard.

### View Definition:
```sql
WITH tweet_source_union AS (
    SELECT
        'ez_tweets' AS source,
        id,
        user_id,
        conversation_id,
        created_at,
        impression_count,
        retweet_count,
        quote_count,
        text,
        tweet_type,
        platform,
        clean_url,
        _inserted_timestamp,
        inserted_timestamp,
        modified_timestamp
    FROM
        {{ ref('twitter__ez_tweets') }}
    UNION ALL
    SELECT
        'silver_tweets' AS source,
        id,
        user_id,
        conversation_id,
        created_at,
        impression_count,
        retweet_count,
        quote_count,
        text,
        tweet_type,
        platform,
        clean_url,
        _inserted_timestamp,
        NULL AS inserted_timestamp,
        NULL AS modified_timestamp
    FROM
        {{ ref('silver__twitter_tweets') }}
    UNION ALL
    SELECT
        'silver_threads' AS source,
        id,
        user_id,
        conversation_id,
        created_at,
        impression_count,
        retweet_count,
        quote_count,
        text,
        tweet_type,
        platform,
        clean_url,
        _inserted_timestamp,
        NULL AS inserted_timestamp,
        NULL AS modified_timestamp
    FROM
        {{ ref('silver__twitter_threads') }}
    UNION ALL
    SELECT
        'silver_missed' AS source,
        id,
        user_id,
        conversation_id,
        created_at,
        impression_count,
        retweet_count,
        quote_count,
        text,
        tweet_type,
        platform,
        clean_url,
        _inserted_timestamp,
        NULL AS inserted_timestamp,
        NULL AS modified_timestamp
    FROM
        {{ ref('silver__twitter_tweets_missed') }}
)
SELECT
    *
FROM
    tweet_source_union
```
## Missing Retweets - `datascience.twitter.debug_missing_retweets`

This view will look at the retweet table and roll the results up to our `ez_tweet` table. It will show the retweet count we have in the `ez_tweets` table, the amount of retweets we have captured in our retweet table (designated by the `num_retweets_captured` column), and then two columns which roll up the specific `user_ids` and `usernames` we have captured in our retweets table. The best way to select from this table is by using the twitter `id` associated with the top of the thread post for a Flipside Dashboard. This view will only show tweets that have been labeled Flipside Dashboard.

### View Definition:
```sql
SELECT
    ez.id,
    ez.user_id,
    ez.conversation_id,
    ez.created_at,
    ez.tweet_type,
    ez.platform,
    ez.retweet_count,
    COUNT(DISTINCT(rt.user_id)) AS num_retweets_captured,
    ARRAY_AGG(DISTINCT rt.user_id) AS retweeted_by_ids,
    ARRAY_AGG(DISTINCT rt.username) AS retweet_usernames,
    ez.inserted_timestamp,
    ez.modified_timestamp,
    ez._inserted_timestamp
FROM
    {{ ref('twitter__ez_tweets') }} ez
LEFT JOIN
    {{ ref('silver__twitter_retweets') }}
    rt
    ON ez.id = rt.id
WHERE
    ez._inserted_timestamp <= SYSDATE() - INTERVAL '1 hour'
    AND ez.tweet_type = 'Dashboard'
    AND ez.platform = 'Flipside'
GROUP BY ALL
```

## Missing Quote Tweets - `datascience.twitter.debug_missing_quote_tweets`

Very similar to the retweet view, this view will look at the quote table and roll the results up to our `ez_tweet` table. It will show the quote tweet count we have in the `ez_tweets` table, the amount of quote tweets we have captured in our quote tweet table (designated by the `num_quote_tweets_captured` column), and then two columns which roll up the specific `user_ids` and `usernames` we have captured in our quote tweets table. The best way to select from this table is by using the twitter `id` associated with the top of the thread post for a Flipside Dashboard. This view will only show tweets that have been labeled Flipside Dashboard.

### View Definition:
```sql
SELECT
    ez.id,
    ez.user_id,
    ez.conversation_id,
    ez.created_at,
    ez.tweet_type,
    ez.platform,
    ez.quote_count,
    COUNT(DISTINCT(qt.quote_tweet_id)) AS num_quote_tweets_captured,
    ARRAY_AGG(DISTINCT qt.user_id) AS quoted_by_ids,
    ARRAY_AGG(DISTINCT u.username) AS quote_usernames,
    ez.inserted_timestamp,
    ez.modified_timestamp,
    ez._inserted_timestamp
FROM
    {{ ref('twitter__ez_tweets') }} ez
LEFT JOIN
    {{ ref('silver__twitter_quote_tweets') }}
    qt
    ON ez.id = qt.id
LEFT JOIN
    {{ ref('silver__twitter_all_users') }}
    u
    ON qt.user_id = u.user_id
WHERE
    ez._inserted_timestamp <= SYSDATE() - INTERVAL '1 hour'
    AND ez.tweet_type = 'Dashboard'
    AND ez.platform = 'Flipside'
GROUP BY ALL
```

## Missing OP Tweets

This query looks for Flipside Dashboard tweets where we do not have the original post/top of the thread tweet in our database. This typically will cause lower impressions as it will be calculating impressions based on a post lower in the thread, instead of the original post where most of the engagement happens. It will show `conversation_ids` where the hours since insertion with no original post brought in, the test is designed to fail if the hours since insertion is >3 hours. There is no view specifically for this query but below is the definition if needed.

| CONVERSATION_ID       | CREATED_AT           | _INSERTED_TIMESTAMP           | PLATFORM | TWEET_TYPE  | HOURS_SINCE_INSERTION |
|-----------------------|----------------------|-------------------------------|----------|-------------|-----------------------|
| 1861528150678683845   | 2024-11-26 21:51:12 | 2024-11-27 00:35:25.195 +0000 | Flipside | Dashboard   | 19.089167             |

```sql
with missing_op as(
    SELECT
        DISTINCT conversation_id::string AS id,
        created_at,
        _inserted_timestamp,
        platform,
        tweet_type
    FROM
        datascience.twitter.ez_tweets
        t1
    WHERE
        NOT EXISTS (
            SELECT
                1
            FROM
                datascience.twitter.ez_tweets
                t2
            WHERE
                t1.conversation_id = t2.id
        )
        AND t1._inserted_timestamp >= SYSDATE() - INTERVAL '1 day'
)
select 
    id as conversation_id,
    created_at,
    _inserted_timestamp,
    platform,
    tweet_type,
    TIMEDIFF(seconds, _inserted_timestamp, sysdate())/3600 as hours_since_insertion
from 
    missing_op
where 
    platform = 'Flipside'
    and tweet_type = 'Dashboard'
    and hours_since_insertion > 3
```