# User Stories

## Authentication

- As a visitor, ISBAT register an account.
- As a registered user, ISBAT log in to my account.
- As a registered user, ISBAT log out of my account.

## User Profile

- As a user, ISBAT view my profile.
- As a user, ISBAT update my profile details and profile picture.
- As a user, ISBAT view other users' profiles.

## Anime

- As a visitor, ISBAT view all available anime.
- As a visitor, ISBAT view details about an anime.
- As a visitor, ISBAT view popular and top-rated anime.
- As a visitor, ISBAT filter anime by genre.
- As an authorized owner, ISBAT add a new anime.
- As an authorized owner, ISBAT update my anime details.
- As an authorized owner, ISBAT delete my anime.
- As an authorized owner, ISBAT upload anime images.

## Characters

- As a visitor, ISBAT view characters belonging to an anime.
- As a visitor, ISBAT view character details such as biography, abilities and voice actor.
- As an authorized owner, ISBAT add a character.
- As an authorized owner, ISBAT update my character details.
- As an authorized owner, ISBAT delete my character.

## Watchlist

- As a user, ISBAT add anime to my watchlist.
- As a user, ISBAT update the watching status of an anime.
- As a user, ISBAT update the number of episodes watched.
- As a user, ISBAT remove anime from my watchlist.
- As a user, ISBAT rate an anime.

## Reviews

- As a visitor, ISBAT read anime reviews.
- As a user, ISBAT write a review for an anime.
- As a user, ISBAT edit my own review.
- As a user, ISBAT delete my own review.

## Likes

- As a user, ISBAT like a review.
- As a user, ISBAT unlike a review.
- As a user, ISBAT like and unlike comments.
- As a visitor, ISBAT view the number of likes.

## Following

- As a user, ISBAT follow another user.
- As a user, ISBAT unfollow another user.
- As a user, ISBAT view my followers.
- As a user, ISBAT view the users I follow.

## Comments

- As a user, ISBAT comment on an anime.
- As a user, ISBAT comment on a character.
- As a user, ISBAT comment on a review.
- As a user, ISBAT reply to an existing comment.
- As a user, ISBAT edit my own comment.
- As a user, ISBAT delete my own comment.
- As a visitor, ISBAT view comments and their replies.

## Authorization

- As a user, ISBAT modify only my own reviews and comments.
- As an authorized owner, ISBAT manage only the anime and characters assigned to me.
- As an administrator, ISBAT assign content owners.
- As an administrator, ISBAT manage all anime, characters and user-generated content.

## Error Handling

- As a visitor, ISBAT see a 404 page when a page does not exist.
- As a user, ISBAT see a 403 page when I try to access an unauthorized page.
- As a user, ISBAT see appropriate error messages when I enter invalid information.

## Additional Features

These features will be implemented after the basic features are completed.

- As a user, ISBAT suggest corrections to anime and character information.
- As an authorized owner, ISBAT approve or reject suggested corrections.
- As a user, ISBAT add characters to my favorites.
- As a visitor, ISBAT search anime and characters using Elasticsearch.
- As a user, ISBAT export my anime watchlist using Celery.
