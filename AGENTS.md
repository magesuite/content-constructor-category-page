# MageSuite_ContentConstructorCategory

## Overview

- Module: `MageSuite_ContentConstructorCategory`
- Namespace: `MageSuite\ContentConstructorCategory`
- Package: `creativestyle/magesuite-content-constructor-category-page`
- GitLab repo: `magesuite/content-constructor-category-page`
- Project: reusable MageSuite module
- Depends on:
  - `MageSuite_ContentConstructorAdmin`: the editor block, the `use_default_components` attribute, the category save observer and the store-data removal plugin
  - `Magento_Catalog` (not declared, comes through `MageSuite_ContentConstructorAdmin`): the `category_form` UI component this module extends

## Summary

Adds the Content Constructor editor to the admin category edit form as a collapsible "Content Constructor" fieldset, so categories can carry Content Constructor components like CMS pages. On store-view scope the fieldset shows a "Use Default Value" checkbox that drops the store-view components on save and falls back to the default-scope ones. The module holds only UI component XML; saving and rendering live in `magesuite-content-constructor-admin` and `magesuite-content-constructor-frontend`.

## Features

### 1. Content Constructor fieldset in the category form

- Entry: `view/adminhtml/ui_component/category_form.xml`, fieldset `content_constructor` (sortOrder 10)
- Logic:
  - `htmlContent` renders `MageSuite\ContentConstructorAdmin\Block\Adminhtml\ContentConstructor\Category` (a virtualType of the admin module's `Constructor` block)
  - the hidden `components` field is filled by the editor JS and posted as the top-level `components` value
  - `MageSuite\ContentConstructorAdmin\Observers\CategoryEditObserver` (`catalog_category_prepare_save`, adminhtml) copies `components` into the `content_constructor_content` attribute
- Gotchas:
  - the `components` field has `source` `page`; the observer reads the raw POST value, so the source does not matter

### 2. "Use Default Value" per store view (MGS-3221)

- Why: overriding default-scope components in a store view required unchecking "Use Default Value" of Layout Update XML in the Design section, which editors did not find
- Entry: field `use_default_components` (checkbox) in `view/adminhtml/ui_component/category_form.xml`
- DB: EAV attribute `use_default_components`, created by `MageSuite\ContentConstructorAdmin\Setup\Patch\Data\UseDefaultComponentsAttribute`
- Logic:
  - visible only when `store_id` has a value (store-view scope)
  - when checked, `CategoryEditObserver` does not set the content and `MageSuite\ContentConstructorAdmin\Plugin\Catalog\Model\Category\RemoveContentConstructorStoreData` removes the store-view value on save
