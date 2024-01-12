
| Static method (cms_admin_tabs) | Object method     | Object method (CMSMSExt)       | Smarty (CMSMSExt)                 | Smarty         |
|--------------------------------|-------------------|--------------------------------|-----------------------------------|----------------|
|                                | CreateFormStart() | ~~XTCreateFormStart()~~&nbsp;* |                                   | {form_start}   |
|                                |                   |                                |  ~~{xt_start_tabs}~~&nbsp;*       |                |
| ::start_tab_headers()          | StartTabHeaders() |                                |                                   |                |
| ::set_tab_header()             | SetTabHeader()    |                                |  ~~{xt_tabheader}~~&nbsp;*        | {tab_header}   |
| ::end_tab_headers()            | EndTabHeaders()   |                                |                                   |                |
| ::start_tab_content()          | StartTabContent() |                                |  ~~{xt_tabcontent_start}~~&nbsp;* | {tab_start}    |
| ::start_tab()                  | StartTab()        |                                |  ~~{xt_tabcontent_end}~~&nbsp;*   |                |
| ::end_tab()                    | EndTab()          |                                |                                   |                |
| ::end_tab_content()            | EndTabContent()   |                                |  ~~{xt_end_tabs}~~&nbsp;*         | {tab_end}      |
|                                |                   |                                |                                   |                |
| ::set_current_tab()            | SetCurrentTab()   |                                |                                   |                |

[*] Deprecated
