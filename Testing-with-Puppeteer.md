# Structure of testing code


    describe('Test suit name', () => {
        let browser;
        let page;`
        const headless = false;
        // Trottling for every action
        const slowMo = 20;
        const puppeteerDefaultTimeout = 10000;
        const jestTimeout = 20000;
        const width = 1920;
       const height = 1080;
        // Open browser in maximum size (works only if browser in UI mode)
        const args = headless ? ['--window-size=${width},${height}'] : ['--start-maximized'];
        // Set timeout for Jest wait
        jest.setTimeout(jestTimeout);

        beforeAll(async () => {
            browser = await puppeteer.launch({
                headless,
                args,
                defaultViewport: null,
                slowMo,
            });
        });

        beforeEach(async () => {
            page = await browser.newPage();
            await page.setDefaultNavigationTimeout(puppeteerDefaultTimeout);
            // Page will open the same size as browser
            await page.setViewport({ width: 0, height: 0 });
        });

        afterEach(async () => {
            // If we start all tests in one browser instance we need clear localStorage after each test
            await page.evaluate(() => {
                localStorage.clear();
            });
            page.close();
        });

        afterAll(() => {
            browser.close();
        });    

        describe('Test section name', () => {
            it('Test name', async () => {
                const url = "https://github.com";
                await page.goto(url, { waitUntill: 'networkidle2' });
            });
        });
    });


# Useful function

## Set element with selector into view


    async function scrollIntoView(page, selector) {
        await page.evaluate(elemSelector => {
            document.querySelector(elemSelector).scrollIntoView();
        }, selector);
    }

## Type text and clean input before typing by default

    async function type(page, selector, text, needClear = true) {
        if (needClear) {
            await page.click(selector, { clickCount: 3 });
            await page.keyboard.press('Backspace');
        }

        await page.type(selector, String(text));
    }

## Get text from first found element by selector (wait for element before)

    async function getText(page, selector, timeout = puppeteerDefaultTimeout) {
        // Wait for element
        await page.waitForSelector(selector, { timeout });

        // Get and return text from element
        const text = await page.evaluate(elementSelector => {
            const element = document.querySelector(elementSelector);
            return element.textContent;
        }, selector);

        return text;
    }   

## Get array of texts from every found element by selector (wait for elements before)

    async function getTexts(page, selector, timeout = puppeteerDefaultTimeout) {
        // Wait for element
        await page.waitForSelector(selector, { timeout });

        // Get text from every found element
        const textsArray = await page.evaluate(elementSelector => {
            const elements = document.querySelectorAll(elementSelector );
            return Array.from(elements).map(element => element.textContent);
        }, selector);

        return textsArray;
    }

## Get classes of elements

    /**
     * Функция для получения списка классов элемента (найденного по selector переданного в виде объекта elementHandle) в виде json-строки
     * @param {*} page
     * @param {*} selector
     * @param {*} elementHandle
     */
    async function getClasses({ page, selector, elementHandle }) {
        let element = elementHandle;
        if (!element) {
            element = await page.waitForSelector(selector);
        }
        const className = await element.getProperty('className');
        const classNameJson = await className.jsonValue();
        return classNameJson;
    }

    /**
     * Функция для проверки вхождения класса className в список классов элемента (найденного по selector или переданного в виде объекта elementHandle)
     * Возвращает true, если класс найден
     * @param {*} page
     * @param {*} selector
     * @param {*} className
     */
    async function isElementHasClass({ page, className, selector, elementHandle }) {
        let classes = selector ? await getClasses({ page, selector }) : await getClasses({ page, elementHandle });
        const hasClass = classes.indexOf(String(className)) !== -1;
        return hasClass;
    }