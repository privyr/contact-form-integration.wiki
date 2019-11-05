## Code that needs to be added
``` javascript
<!-- --- Privyr Contact Form Integration ---  -->
<script src="https://ei.privyr.com/v2/pvyr-cf.min.js"></script>
<script>
window['_pvyr_cf_code'] = '<Enter license code here>';
window['_pvyr_cf_id'] = '<Enter form id here>';
window['_pvyr_cf_name'] = '<Enter form name here>';
window['_pvyr_cf_ele'] = '<Enter form element here>';
window['_pvyr_cf_all_forms'] = '<Enter true if all forms need to be synced>';
window['_pvyr_host'] = 'privyr.com';
(function (c, n, e, p) {
    window['_privyr_cf'] = PrivyrGenericCfIntegration.run({"license_code": window['_pvyr_cf_code'], "form_id": window['_pvyr_cf_id'], "form_name": window['_pvyr_cf_name'], "form_ele": window['_pvyr_cf_ele'], "all_forms": window['_pvyr_cf_all_forms']});
})(window, document);
</script>
<!-- --- End Privyr Contact Form Integration ----->
```

#### Parameters Explanation:
1. `_pvyr_cf_code`: user_profile_code in UserProfile table
2. `_pvyr_cf_id`: Form id that need to be integrated
3. `_pvyr_cf_name`: Form name that needs to be integrated
4. `_pvyr_cf_ele`: Form element(html element)
5. `_pvyr_cf_all_forms`: Boolean, true if all forms need to be integrated

> add only one of 2, 3, 4, 5  