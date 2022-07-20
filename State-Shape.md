## Workspaces View State Shape (logged in home)
```
store = {
  session: {},
  workspaces: {
    workspaceId: {
      workspaceData,
      boards: {
        boardId: {
          boardData,
        },
      },
    },
  },
};
```

## State Shape Upon first board load
```
store = {
  session: {},
  workspaces: {
    workspaceId: {
      workspaceData,
      boards: {
        boardId: {
          boardData,
          stacks: {
            stackId: {
              stackData,
              cards: {
                cardId: {
                  cardData,
                  checklist: {
                    checklistId: {
                      checklistData,
                      checklistItem: {
                        checklistItemId: {
                          checklistItemData,
                        },
                      },
                    },
                  },
                },
              },
            },
          },
        },
      },
    },
  },
};
```