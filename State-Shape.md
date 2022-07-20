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
}
```