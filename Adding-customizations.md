Customizing the Qliro One module (or any Magento 2 extension) should follow Magento’s coding standards and extension mechanisms to ensure compatibility, maintainability, and upgradability.

Following Magento’s guidelines will:
- Reduce the risk of breaking changes during upgrades.
- Keep the core module code intact for easier updates.
- Maintain a clear separation between vendor code and your custom logic.

## Recommended Customization Approaches

### 1. **Events & Observers**
Listen to Magento or module-specific events to extend or modify functionality without overriding core classes.  
**Reference:** [Magento DevDocs – Events and Observers](https://developer.adobe.com/commerce/php/development/components/events-and-observers/)

### 2. **Plugins (Interceptors)**
Use before/after/around methods to intercept and alter public method behavior without class rewrites.  
**Reference:** [Magento DevDocs – Plugins](https://developer.adobe.com/commerce/php/development/components/plugins/)

### 3. **Dependency Injection (DI)**
Override classes or inject your own implementations via `di.xml` rather than directly editing module files.  
**Reference:** [Magento DevDocs – Dependency Injection](https://developer.adobe.com/commerce/php/development/components/dependency-injection/)

### 4. **Layout XML and UI Components**
Adjust frontend rendering using layout XML updates and UI component customizations instead of altering templates directly.  
**Reference:** [Magento DevDocs – Layout XML](https://developer.adobe.com/commerce/frontend-core/guide/layouts/)  
**Reference:** [Magento DevDocs – UI Components](https://developer.adobe.com/commerce/frontend-core/ui-components/)

### 5. **Configuration (`etc/adminhtml/system.xml`)**
Add or modify configuration options using Magento’s configuration XML files.  
**Reference:** [Magento DevDocs – Configuration](https://developer.adobe.com/commerce/php/development/components/configuration/)

> [!WARNING] 
> **What to Avoid**
>- Editing files directly in `vendor/qliro/module-qliroone` (changes will be lost on update).
>- Placing third-party modules in `app/code` unless absolutely necessary (Composer-managed installs are recommended).
>- Hardcoding logic instead of leveraging Magento’s extensibility mechanisms.

> [!NOTE] 
> **Official Magento Coding Standards:**  
> - [Magento DevDocs – Coding Standards](https://developer.adobe.com/commerce/php/coding-standards/)
> - [Magento DevDocs – Extension Best Practices](https://developer.adobe.com/commerce/php/development/build/extensibility-best-practices/)

> [!NOTE]
> **Useful Qliro One Links:**
> - **Qliro One Magento 2 GitHub Repository** – [https://github.com/Qliro/Magento-2](https://github.com/Qliro/Magento-2)  
> - **Qliro Checkout Documentation** – [https://developers.qliro.com/docs/qliro-checkout](https://developers.qliro.com/docs/qliro-checkout)  
> - **Qliro API Documentation** – [https://developers.qliro.com/docs/api](https://developers.qliro.com/docs/api)  
> - **Qliro on-site material** - [https://developers.qliro.com/docs/on-site-material](https://developers.qliro.com/docs/on-site-material)