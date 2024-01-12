Tu! Tätähän ei selvitä Erkkikään, joten eka yritelmä:

| Static method (cms_admin_tabs) | Object method | Object method (CMSMSExt) | Smarty (CMSMSExt) | Smarty |
|-----------------------|-------------------|---------------------------------------|---------------------------------------|----------------|
|                       | CreateFormStart() | ~~XTCreateFormStart()~~&nbsp;<sup>1</sup> |                                   | {form_start}   |
|                       |                   |                                       |  ~~{xt_start_tabs}~~&nbsp;<sup>1</sup>|                |
| ::start_tab_headers() | StartTabHeaders() |                                       |                                       |                |
| ::set_tab_header()    | SetTabHeader()    |                                       |  ~~{xt_tabheader}~~&nbsp;<sup>1</sup> | {tab_header}   |
| ::end_tab_headers()   | EndTabHeaders()   |                                       |                                       |                |
| ::start_tab_content() | StartTabContent() |                                       |  ~~{xt_tabcontent_start}~~&nbsp;<sup>1</sup> | {tab_start} |
| ::start_tab()         | StartTab()        |                                       |                                       |                |
| ::end_tab()           | EndTab()          |                                       |  ~~{xt_tabcontent_end}~~&nbsp;<sup>1</sup> |           |
| ::end_tab_content()   | EndTabContent()   |                                       |  ~~{xt_end_tabs}~~&nbsp;<sup>1</sup>  | {tab_end}      |
|                       |                   |                                       |                                       | {form_end}     |

<sup>1</sup> Deprecated  
<sup>2</sup> Optional  
<sup>3</sup> Not implemented  
