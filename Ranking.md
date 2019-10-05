## Introduction
The ranking service is a powerful set of features to help you move nodes around in your form. It preserves the order in which you want your inputs or html elements to appear in your forms.

## List of available methods
[add]() - [after]() - [ahead]() - [before]() - [down]() - [inRanking]() - [last]() - [move]() - [rank]() - [remove]() - [reverse]() - [shuffle]() - [sortByRank]() - [toggle]() - [toIndex]() - [toRank]() - [up]()

## add
Add an node in the rankings.  
Return the rank of the new node.

```php
$form->ranking->add($input);
```

## after
Move the node after another node in the ranking.

```php
$form->ranking->move($node)->after($afterNode);
```