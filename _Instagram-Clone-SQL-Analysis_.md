# **"Instagram-Clone-SQL-Analysis"**

**✅ \*\*Instagram Clone SQL Analysis – Questions to Solve\*\***

**👤 \*\*User-Centric Analysis\*\***

1\. Who are the top 10 oldest users by signup date?  
2\. Which users have uploaded the most photos?  
3\. Find users who haven’t posted any photos.  
4\. List users who joined in 2017\.  
5\. Which users joined the platform and gained the most followers?

\---

**📸 \*\*Post & Media Analysis\*\***

6\. What are the top 10 most liked photos?  
7\. Which user’s photos have received the highest total likes?  
8\. What is the average number of photos posted per user?  
9\. Find the first photo ever uploaded on the platform.  
10\. Which users uploaded the most photos in a single month?

\---

**❤️ \*\*Like Analysis\*\***

11\. Who are the top 10 users who liked the most photos?  
12\. Find photos with more than 50 likes.  
13\. What is the average number of likes per photo?  
14\. Which photo received likes from the most unique users?

\---

**💬 \*\*Comment Analysis\*\***

15\. Who has commented the most?  
16\. What is the average number of comments per photo?  
17\. List all photos with no comments.  
18\. Which users commented on their own photos?

\---

**🔁 \*\*Follower/Following Network\*\***

19\. Who has the most followers?  
20\. Who follows the most users?  
21\. Find mutual followers between two specific users.  
22\. List users who follow every other user.  
23\. Which users have no followers?

\---

**🏷️ \*\*Hashtag/Tag Analysis\*\***

24\. What are the top 10 most popular tags?  
25\. Which tags are used the most by a specific user?  
26\. Find tags that are associated with the most liked photos.  
27\. List photos with no tags.

\---

**📈 \*\*Growth & Trend Analysis\*\***

28\. How many users signed up each month?  
29\. How many photos are uploaded per month?  
30\. What is the trend of likes over time?  
31\. What is the average engagement (likes \+ comments) per photo over time?

\---

**🎯 \*\*Challenge or Bonus Tasks\*\***

32\. Find the user who is most active across all activities (posts \+ likes \+ comments).  
33\. Determine the top 5 influencers (users with high followers and high photo likes).  
34\. What is the most common time of day for posting?  
35\. Build a leaderboard of top 10 users based on total engagement (likes \+ comments on their photos).

—

**1\. Who are the top 10 oldest users by signup date?**  
SELECT id, username, created\_at  
FROM users  
ORDER BY created\_at ASC  
LIMIT 10;

**2\. Which users have uploaded the most photos?**  
SELECT u.id, u.username, COUNT(p.id) AS photo\_count  
FROM users u  
JOIN photos p ON u.id \= p.user\_id  
GROUP BY u.id, u.username  
ORDER BY photo\_count DESC  
LIMIT 10;  
**3\. Find users who haven’t posted any photos.**  
SELECT id, username  
FROM users  
WHERE id NOT IN (SELECT user\_id FROM photos);

**4\. List users who joined in 2017\.**  
SELECT id, username, created\_at  
FROM users  
WHERE YEAR(created\_at) \= 2017;

**5\. Which users joined the platform and gained the most followers?**  
SELECT u.id, u.username, follower\_counts.follower\_count  
FROM users u  
JOIN (  
    SELECT  
        followee\_id,  
        COUNT(follower\_id) AS follower\_count  
    FROM follows  
    GROUP BY followee\_id  
    ORDER BY follower\_count DESC  
    LIMIT 10  
) AS follower\_counts ON u.id \= follower\_counts.followee\_id;

**6\. What are the top 10 most liked photos?**  
SELECT photo\_id, COUNT(user\_id) AS like\_count  
FROM likes  
GROUP BY photo\_id  
ORDER BY like\_count DESC  
LIMIT 10;

**7\. Which user’s photos have received the highest total likes?**  
SELECT u.id, u.username, SUM(like\_counts.like\_count) AS total\_likes  
FROM users u  
JOIN (SELECT photo\_id, user\_id, COUNT(user\_id) AS like\_count  
      FROM likes  
      JOIN photos ON likes.photo\_id \= photos.id  
      GROUP BY photo\_id, user\_id) AS like\_counts ON u.id \= like\_counts.user\_id  
GROUP BY u.id, u.username  
ORDER BY total\_likes DESC  
LIMIT 10;

**8\. What is the average number of photos posted per user?**  
SELECT AVG(photo\_count) AS average\_photos\_per\_user  
FROM (SELECT user\_id, COUNT(\*) AS photo\_count FROM photos GROUP BY user\_id) AS user\_photo\_counts;

**9\. Find the first photo ever uploaded on the platform.**  
SELECT id, user\_id, created\_dat  
FROM photos  
ORDER BY created\_dat ASC  
LIMIT 1;

**10\. Which users uploaded the most photos in a single month?**  
SELECT user\_id, YEAR(created\_dat) AS year, MONTH(created\_dat) AS month, COUNT(\*) AS photo\_count  
FROM photos  
GROUP BY user\_id, YEAR(created\_dat), MONTH(created\_dat)  
ORDER BY photo\_count DESC  
LIMIT 10;

**11\. Who are the top 10 users who liked the most photos?**  
SELECT user\_id, COUNT(photo\_id) AS like\_count  
FROM likes  
GROUP BY user\_id  
ORDER BY like\_count DESC  
LIMIT 10;

**12\. Find photos with more than 50 likes.**  
SELECT photo\_id, COUNT(user\_id) AS like\_count  
FROM likes  
GROUP BY photo\_id  
HAVING COUNT(user\_id) \> 50;

**13\. What is the average number of likes per photo?**  
SELECT AVG(like\_count) AS average\_likes\_per\_photo  
FROM (SELECT photo\_id, COUNT(\*) AS like\_count FROM likes GROUP BY photo\_id) AS photo\_like\_counts;

**14\. Which photo received likes from the most unique users?**  
SELECT photo\_id, COUNT(DISTINCT user\_id) AS unique\_liker\_count  
FROM likes  
GROUP BY photo\_id  
ORDER BY unique\_liker\_count DESC  
LIMIT 1;

**15\. Who has commented the most?**  
SELECT user\_id, COUNT(\*) AS comment\_count  
FROM comments  
GROUP BY user\_id  
ORDER BY comment\_count DESC  
LIMIT 1;

**16\. What is the average number of comments per photo?**  
SELECT AVG(comment\_count) AS average\_comments\_per\_photo  
FROM (SELECT photo\_id, COUNT(\*) AS comment\_count FROM comments GROUP BY photo\_id) AS photo\_comment\_counts;

**17\. List all photos with no comments.**  
SELECT id  
FROM photos  
WHERE id NOT IN (SELECT photo\_id FROM comments);

**18\. Which users commented on their own photos?**  
SELECT DISTINCT c.user\_id  
FROM comments c  
JOIN photos p ON c.photo\_id \= p.id  
WHERE c.user\_id \= p.user\_id;

**19\. Who has the most followers?**  
SELECT followee\_id AS user\_id, COUNT(follower\_id) AS follower\_count  
FROM follows  
GROUP BY followee\_id  
ORDER BY follower\_count DESC  
LIMIT 1;

**20\. Who follows the most users?**  
SELECT follower\_id AS user\_id, COUNT(followee\_id) AS following\_count  
FROM follows  
GROUP BY follower\_id  
ORDER BY following\_count DESC  
LIMIT 1;

**21\. Find mutual followers between two specific users.**  
SELECT f1.follower\_id AS mutual\_follower  
FROM follows f1  
JOIN follows f2 ON f1.follower\_id \= f2.followee\_id AND f1.followee\_id \= f2.follower\_id  
WHERE f1.followee\_id \= 'UserA\_ID' AND f2.followee\_id \= 'UserB\_ID';

**22\. List users who follow every other user.**  
SELECT follower\_id  
FROM follows  
GROUP BY follower\_id  
HAVING COUNT(DISTINCT followee\_id) \= (SELECT COUNT(\*) FROM users) \- 1;

**23\. Which users have no followers?**  
SELECT id, username  
FROM users  
WHERE id NOT IN (SELECT follower\_id FROM follows);

**24\. What are the top 10 most popular tags?**  
SELECT t.tag\_name, COUNT(pt.photo\_id) AS tag\_count  
FROM tags t  
JOIN photo\_tags pt ON t.id \= pt.tag\_id  
GROUP BY t.tag\_name  
ORDER BY tag\_count DESC  
LIMIT 10;

**25\. Which tags are used the most by a specific user?**  
SELECT t.tag\_name, COUNT(pt.photo\_id) AS tag\_count  
FROM tags t  
JOIN photo\_tags pt ON t.id \= pt.tag\_id  
JOIN photos p ON pt.photo\_id \= p.id  
WHERE p.user\_id \= 'specific\_user\_id'  
GROUP BY t.tag\_name  
ORDER BY tag\_count DESC  
LIMIT 10;

**26\. Find tags that are associated with the most liked photos.**  
SELECT t.tag\_name, SUM(like\_counts.like\_count) AS total\_likes  
FROM tags t  
JOIN photo\_tags pt ON t.id \= pt.tag\_id  
JOIN (SELECT photo\_id, COUNT(\*) AS like\_count FROM likes GROUP BY photo\_id) AS like\_counts ON pt.photo\_id \= like\_counts.photo\_id  
GROUP BY t.tag\_name  
ORDER BY total\_likes DESC  
LIMIT 10;

**27\. List photos with no tags.**  
SELECT id  
FROM photos  
WHERE id NOT IN (SELECT photo\_id FROM photo\_tags);

**28\. How many users signed up each month?**  
SELECT YEAR(created\_at) AS year, MONTH(created\_at) AS month, COUNT(\*) AS signup\_count  
FROM users  
GROUP BY YEAR(created\_at), MONTH(created\_at)  
ORDER BY YEAR(created\_at), MONTH(created\_at);  
**29\. How many photos are uploaded per month?**  
SELECT YEAR(created\_dat) AS year, MONTH(created\_dat) AS month, COUNT(\*) AS upload\_count  
FROM photos  
GROUP BY YEAR(created\_dat), MONTH(created\_dat)  
ORDER BY YEAR(created\_dat), MONTH(created\_dat);

**30\. What is the trend of likes over time?**  
SELECT YEAR(created\_at) AS year, MONTH(created\_at) AS month, COUNT(\*) AS like\_count  
FROM likes  
GROUP BY YEAR(created\_at), MONTH(created\_at)  
ORDER BY YEAR(created\_at), MONTH(created\_at);

**31\. What is the average engagement (likes \+ comments) per photo over time?**  
SELECT  
    YEAR(p.created\_dat) AS year,  
    MONTH(p.created\_dat) AS month,  
    AVG(COALESCE(like\_counts.like\_count, 0\) \+ COALESCE(comment\_counts.comment\_count, 0)) AS average\_engagement  
FROM photos p  
LEFT JOIN (SELECT photo\_id, COUNT(\*) AS like\_count FROM likes GROUP BY photo\_id) AS like\_counts ON p.id \= like\_counts.photo\_id  
LEFT JOIN (SELECT photo\_id, COUNT(\*) AS comment\_count FROM comments GROUP BY photo\_id) AS comment\_counts ON p.id \= comment\_counts.photo\_id  
GROUP BY YEAR(p.created\_dat), MONTH(p.created\_dat)  
ORDER BY YEAR(p.created\_dat), MONTH(p.created\_dat);

**32\. Find the user who is most active across all activities (posts \+ likes \+ comments).**  
SELECT user\_id, SUM(activity\_count) AS total\_activity  
FROM (  
    SELECT user\_id, COUNT(\*) AS activity\_count FROM photos GROUP BY user\_id  
    UNION ALL  
    SELECT user\_id, COUNT(\*) AS activity\_count FROM likes GROUP BY user\_id  
    UNION ALL  
    SELECT user\_id, COUNT(\*) AS activity\_count FROM comments GROUP BY user\_id  
) AS all\_activities  
GROUP BY user\_id  
ORDER BY total\_activity DESC  
LIMIT 1;

**33\. Determine the top 5 influencers (users with high followers and high photo likes).**  
WITH user\_followers AS (  
    SELECT  
        followee\_id AS user\_id,  
        COUNT(follower\_id) AS follower\_count  
    FROM follows  
    GROUP BY followee\_id  
),  
user\_photo\_likes AS (  
    SELECT  
        p.user\_id,  
        SUM(COUNT(l.photo\_id)) OVER (PARTITION BY p.user\_id) AS total\_likes  
    FROM photos p  
    JOIN likes l ON p.id \= l.photo\_id  
    GROUP BY p.user\_id, p.id  
),  
normalized\_followers AS (  
    SELECT  
        user\_id,  
        (follower\_count \- (SELECT MIN(follower\_count) FROM user\_followers)) /  
        ((SELECT MAX(follower\_count) FROM user\_followers) \- (SELECT MIN(follower\_count) FROM user\_followers)) AS normalized\_follower\_score  
    FROM user\_followers  
),  
normalized\_likes AS (  
    SELECT  
        user\_id,  
        (total\_likes \- (SELECT MIN(total\_likes) FROM user\_photo\_likes)) /  
        ((SELECT MAX(total\_likes) FROM user\_photo\_likes) \- (SELECT MIN(total\_likes) FROM user\_photo\_likes)) AS normalized\_like\_score  
    FROM user\_photo\_likes  
)  
SELECT  
    nf.user\_id,  
    (nf.normalized\_follower\_score \+ nl.normalized\_like\_score) AS combined\_score  
FROM normalized\_followers nf  
JOIN normalized\_likes nl ON nf.user\_id \= nl.user\_id  
ORDER BY combined\_score DESC  
LIMIT 5;

**34\. What is the most common time of day for posting?**  
SELECT HOUR(created\_dat) AS hour\_of\_day, COUNT(\*) AS post\_count  
FROM photos  
GROUP BY HOUR(created\_dat)  
ORDER BY post\_count DESC  
LIMIT 1;

**35\. Build a leaderboard of top 10 users based on total engagement (likes \+ comments on their photos).**  
SELECT  
    p.user\_id,  
    SUM(COALESCE(like\_counts.like\_count, 0\) \+ COALESCE(comment\_counts.comment\_count, 0)) AS total\_engagement  
FROM photos p  
LEFT JOIN (SELECT photo\_id, COUNT(\*) AS like\_count FROM likes GROUP BY photo\_id) AS like\_counts ON p.id \= like\_counts.photo\_id  
LEFT JOIN (SELECT photo\_id, COUNT(\*) AS comment\_count FROM comments GROUP BY photo\_id) AS comment\_counts ON p.id \= comment\_counts.photo\_id  
GROUP BY p.user\_id  
ORDER BY total\_engagement DESC  
LIMIT 10;

*– Lomada Siva Rami Reddy.*