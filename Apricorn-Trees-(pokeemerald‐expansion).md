# [Apricorn Trees (pokeemerald-expansion)](https://github.com/GraionDilach/spinarakgreen/tree/pokeemerald-expansion-apricorntrees)

This branch reimplements the GSC Apricorn Tree functionality on top of pokeemerald-expansion version 1.8.X.

![apricot_tree](https://github.com/GraionDilach/spinarakgreen/assets/1136302/0f0c3f8c-1130-42f2-9f3c-8a31d6bcf98a)

### Developer info

Includes a recolored GSC apricorn tree for 1x1 tiles and an edited-to-1x2 variant to equalize the size with grown berries.

Depends on ghoulslash's Expanded Overworlds branch for the time being (likely going to be rebased on top of 1.9.0 if that gets dynamic palettes).

This feature branch stores the tree states' using a bitfield in `SaveBlock3` where each tree uses a single bit.

Has support for ghoulslash's Item Descriptions, just uncomment the commented out lines from https://github.com/rh-hideout/pokeemerald-expansion/commit/d63bfde179ca2bda9d8ae5479fdd81fa84f794e3#diff-0b5bfa68c44956929a335c2bec2960943f680fcbfd7a3ebdecc4997260f01301R21

### Adding a new apricorn tree

To add a new tree, first expand the tree list in `include/constants/apricorn_tree.h`.

```diff
#define APRICORN_TREE_NONE 0

+#define APRICORN_TREE_ROUTE101_RED_SAPLING 1

#define APRICORN_TREE_COUNT 32
```

then list it's data in `src/data/apricorns.h`.

```diff
const struct ApricornTree gApricornTrees[APRICORN_TREE_COUNT] =
{
    [APRICORN_TREE_NONE] =
    {
        .isSapling = FALSE,
        .apricornType = APRICORN_RED,
    },

+   [APRICORN_TREE_ROUTE101_RED_SAPLING] =
+   {
+       .isSapling = TRUE, // Saplings grow a single apricot each day, trees grow two.
+       .apricornType = APRICORN_RED,
+   },
};
```
Afterwards, just place your new tree using porymap.
Similarly to berries, the Sight Radius / Berry Tree ID field is used for the tree's ID.

![image](https://github.com/GraionDilach/spinarakgreen/assets/1136302/8b72f0dd-e99c-4be5-9a1a-898053ab25a0)


### Add a new apricorn type

After you created your new item, expand the apricorn list in `include/constants/apricorn_tree.h`.

```diff
#define APRICORN_BLACK     6
+#define APRICORN_BROWN     7

-#define APRICORN_COUNT     7
+#define APRICORN_COUNT     8
```

then expand the lookup table in `src/data/apricorns.h` with your new apricorn and also ApricornTree's apricorn bits if necessary
```diff
const u16 ApricornTypes[APRICORN_COUNT] =
{
    [...]
    [APRICORN_BLACK]  = ITEM_BLACK_APRICORN,
+   [APRICORN_BROWN]  = ITEM_BROWN_APRICORN,
};

struct ApricornTree
{
    u8 isSapling:1;
-   u8 apricornType:3; // ensure that there's enough bits for APRICORN_COUNT, default 7 is 3 bits
+   u8 apricornType:4; // ensure that there's enough bits for APRICORN_COUNT, default 7 is 3 bits
-   // u8 padding:4;
+   // u8 padding:3;
};
