# Overview
This guide explains how to use the shared **Library**, an experimental feature for sharing and importing quests and campaigns across decks.

This guide has 4 parts:

- [Enabling the Shared Library](#enabling-the-shared-library) - How to enable the shared Library on your local deck.

- [Importing from the Library](#importing-from-the-library) - How to browse and import quests or campaigns into your own deck.

- [How Library Imports Work](#how-library-imports-work) - What gets copied, what doesn’t, and how imported content behaves.

- [Sharing to the Library](#sharing-to-the-library) - A preview of a planned feature for sharing your content to the Library.

---

# Enabling the Shared Library

By default, each deck starts with the Shared Library disabled. To enable it, you must be the **Owner** of the deck.

To enable the Shared Library:

1. Click the **Admin** dropdown menu in the top-right corner.
2. Select **Site Configuration** at the top of the dropdown.
3. Scroll to the bottom of the page and expand the **Advanced** section.

   > **Note:** Only the deck Owner can edit the options in this section.

4. Check the box labeled **Enable Shared Library – EXPERIMENTAL WIP**.
5. Click the **Update** button just below it.
6. Done! You’ve now enabled the Shared Library on your deck.

Have fun exploring the content others have made in the next section!

---

# Importing from the Library

The Shared Library lets you import quests and campaigns that were published to a central shared deck. You can use this to bring in starter templates, reusable tasks, or entire pre-built campaigns from other teams.

Once the Shared Library is enabled, the **Library** tab will appear in the sidebar for staff users.

## Importing a Quest Individually

1. Open the **Library** tab from the sidebar. This will take you to the **Quests** tab by default.
2. Browse or search quests, then click a quest to open its preview panel where you can see details.
3. In the preview panel, click the **Import** button.
4. You’ll be taken to a confirmation screen with more quest details with **Cancel** and **Import** options. Click the green **Import** button to proceed.
5. You’ll be redirected to the **Drafts** page — all imported quests start as drafts so you can review and edit them before publishing.

   > **Note:** A direct link to the imported quest will appear in the success message at the top of the screen.

## Importing a Campaign

When importing a campaign, **all quests within that campaign will be imported as well**. For more details on what gets copied and how it behaves, see [Importing an Entire Campaign](#importing-an-entire-campaign).

1. Open the **Library** tab from the sidebar and navigate to the **Campaigns** tab.
2. Browse or search for campaigns.
3. In the **Actions** column, click the **Import** button next to the campaign you want to bring into your deck.
4. You’ll be taken to a confirmation screen showing the campaign details, along with **Cancel** and **Import** options. Click the green **Import** button to continue.

   > **Note:** You can also click **View Details** from the same column to preview the campaign. This shows the same information as the confirmation page, but without the import buttons.

5. Below the campaign description is a list of all quests included in the campaign. Each one has a collapsible preview — similar to the **Quests** tab — where you can view quest details and optionally import individual quests instead of the entire campaign.
6. After confirming, you’ll be redirected to the **Inactive** page — all imported campaigns start as inactive so you can review and edit them before publishing.

   > **Note:** A direct link to the imported campaign will appear in the success message at the top of the screen.

---

# How Library Imports Work

When you import content from the Shared Library, it is **copied** into your deck — not linked. This means you are free to edit quests and campaigns without affecting the original version in the Library. 


## Importing an Individual Quest

This section explains what happens when you import individual quests from the Shared Library, and what data is preserved during the process.

When you import a single quest:

- A **copy** of the quest is created in your deck.
- The imported quest appears in your **Drafts**, allowing you to review and edit it before publishing.
- Key data like **XP**, **badges**, **objectives**, and **content sections** are preserved.
- If the quest is part of a campaign in the Library, the **campaign is not imported** with it.
- The quest includes a hidden reference to its original source. This is currently used to prevent importing the same quest more than once.
- If you need a second copy of an imported quest, use the **Copy** button on the quest in your own deck — not the Library import again.


## Importing an Entire Campaign

When you import a campaign:

- The campaign and **all its quests** are copied into your deck.
- The campaign appears under your **Inactive** campaigns.
- All associated quests are imported as **drafts**, just like when importing individually.
- The campaign structure — including **quest order**, **XP totals**, and **badges** — is preserved.
- You can activate and publish the campaign once you've made any desired changes.

> **Note:** You can still preview and import individual quests from within a campaign before importing the full thing — useful if you only want a specific quest.

### Overwriting Behavior

If one or more quests in the campaign were already imported individually and then edited, **those edits will be overwritten** when you import the full campaign.

To preserve your changes:

1. **Copy** any edited quests before importing the campaign. The **Copy** button in your deck creates a new version that will not be overwritten.
2. Import the campaign as normal.
3. Replace the newly imported (unmodified) versions with your edited copies inside the campaign.

This extra step is temporary — future versions may allow more flexible merging or conflict resolution.

---

# Sharing to the Library

This feature is not yet available, but it’s planned for future development.

The goal of **Sharing to the Library** is to allow deck owners to publish selected quests or entire campaigns to the Shared Library, making them available for import by other decks. This would make it easier to:

- Share standardized templates
- Contribute reusable quests to your organization
- Keep content in sync across multiple decks

The ability to publish content will likely be restricted to **deck owners** and may involve an approval step or visibility controls.

> **Note:** No content from your deck is shared to the Library unless explicitly published. Until this feature is released, the Library remains read-only.

Stay tuned — we’ll update this section once the implementation is complete.