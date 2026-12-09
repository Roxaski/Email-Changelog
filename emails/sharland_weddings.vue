<template>
    <Layout body-class="bg-[#5953b3]">
        <link rel="preconnect" href="https://fonts.googleapis.com">
        <link rel="preconnect" href="https://fonts.gstatic.com">
        <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
        <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&display=swap" rel="stylesheet">

        <!-- pre header -->
         <div class="hidden max-h-0 overflow-hidden text-[0px] leading-[0] opacity-0" style="display:none;">
            Here's everything new and updated on Sharland Weddings
            &#847;&zwnj;&nbsp;&#847;&zwnj;&nbsp;&#847;&zwnj;&nbsp;&#847;&zwnj;&nbsp;&#847;&zwnj;&nbsp;
        </div>

        <!-- banner -->
        <Section class="text-center font-Great-Vibes">
            <Container class="max-w-full">
                <div>
                    <img src="https://roxaski.github.io/Email-Changelog/assets/banner/sharland_weddings/banner.jpg" width="1200" class="mx-auto block w-full" alt="wedding banner">

                    <Text class="font-['Great_Vibes',cursive] [word-spacing:.35em] -mt-55 text-7xl text-white max-sm:-mt-22 max-sm:text-4xl">Sharland Weddings</Text>
                    
                    <Text class="font-['Poppins',sans-serif] tracking-[.1em] -mt-10 text-3xl text-white max-sm:-mt-7 max-sm:text-xl">CHANGELOG</Text>
                </div>
            </Container>
        </Section>

        <!-- wedding garland graphic -->
        <img src="https://roxaski.github.io/Email-Changelog/assets/other/wedding_garland.png" width="600" class="mx-auto block w-full max-w-[600px] max-sm:w-4/5" alt="wedding garland">

        <!-- changelog list -->
        <Section class="px-5 py-2 font-poppins">
            <Container class="max-w-full">
                <Heading class="font-medium underline underline-offset-1 pb-8 pt-4 text-2xl text-white max-sm:pb-4 max-sm:pt-2 max-sm:text-lg">Bug Fixes</Heading>

                <ul class="list-none p-0 m-0 text-base text-white">
                    <li class="mb-5">
                        <span class="mr-1 font-medium capitalize rounded bg-[#433e97] px-2 py-1 text-xs text-white">bug fix</span>
                        Fixed focus not being correctly applied to various elements within the gallery page
                    </li>
                </ul>

                <ul class="list-none p-0 m-0 text-base text-white">
                    <li class="mb-5">
                        <span class="mr-1 font-medium capitalize rounded bg-[#433e97] px-2 py-1 text-xs text-white">bug fix</span>
                        Fixed zoom scale being mismatched within CSS and JavaScript
                    </li>
                </ul>
            </Container>
        </Section>

        <Section class="px-5 py-2 font-poppins">
            <Container class="max-w-full">
                <Heading class="font-medium underline underline-offset-1 pb-8 pt-4 text-2xl text-white max-sm:pb-4 max-sm:pt-2 max-sm:text-lg">Improvements</Heading>

                <ul class="list-none p-0 m-0 text-base text-white">
                    <li class="mb-5">
                        <span class="mr-1 font-medium capitalize rounded bg-[#433e97] px-2 py-1 text-xs text-white">improvements</span>
                        Minor code cleanup
                    </li>
                </ul>

                <ul class="list-none p-0 m-0 text-base text-white">
                    <li class="mb-5">
                        <span class="mr-1 font-medium capitalize rounded bg-[#433e97] px-2 py-1 text-xs text-white">improvements</span>
                        Added a guard clause within the gallery page for keyboard users when escape key is pressed in order to stop the rest of the code from running unnecessarily
                    </li>
                </ul>

                <ul class="list-none p-0 m-0 text-base text-white">
                    <li class="mb-5">
                        <span class="mr-1 font-medium capitalize rounded bg-[#433e97] px-2 py-1 text-xs text-white">improvements</span>
                        Changed the way that the alt, src and srcset attributes get removed when the lightbox is closed
                    </li>
                </ul>

                <ul class="list-none p-0 m-0 text-base text-white">
                    <li class="mb-5">
                        <span class="mr-1 font-medium capitalize rounded bg-[#433e97] px-2 py-1 text-xs text-white">improvements</span>
                        Alt tags within the lightbox now have a brighter color attached to them in order to make them easier to read if the images fail to load
                    </li>
                </ul>

                <ul class="list-none p-0 m-0 text-base text-white">
                    <li class="mb-5">
                        <span class="mr-1 font-medium capitalize rounded bg-[#433e97] px-2 py-1 text-xs text-white">improvements</span>
                        Other minor adjustments and improvements
                    </li>
                </ul>
            </Container>
        </Section>

        <Section class="px-5 py-2 font-poppins">
            <Container class="max-w-full">
                <Heading class="font-medium underline underline-offset-1 pb-8 pt-4 text-2xl text-white max-sm:pb-4 max-sm:pt-2 max-sm:text-lg">Accessibility</Heading>

                <ul class="list-none p-0 m-0 text-base text-white">
                    <li class="mb-5">
                        <span class="mr-1 font-medium capitalize rounded bg-[#433e97] px-2 py-1 text-xs text-white">improvements</span>
                        Added reduced motion selector for hamburger menu opening and closing animations
                    </li>
                </ul>
            </Container>
        </Section>

        <!-- site button link -->
        <Section class="pt-8 pb-4 bg-[#413b9c] font-poppins">
            <img src="https://roxaski.github.io/Email-Changelog/assets/other/wedding_garland_bottom.png" width="1449" class="mb-5 w-full" alt="wedding garland"/>

            <Heading class="font-['Poppins',sans-serif] capitalize text-2xl text-white text-center font-light pb-1">check out what's new</Heading>

            <div class="text-2xl px-5 p-5 text-center font-small">
                <a href="https://roxaski.github.io/Sharland-Weddings/" class="px-6 py-3 inline-block rounded-lg bg-[#292477] text-white text-base font-normal no-underline shadow-md">
                    Sharland Weddings
                </a>
            </div>
        </Section>

        <!-- footer -->
        <Section class="px-3 py-4 text-center bg-[#5953b3] font-poppins">
            <Text class="text-xs text-white">
                There is no <span class="underline">unsubscribe</span> button to this email, because it was crafted with passion and love for my beautiful partner.
            </Text>
            
            <Text class="m-5 text-xs text-white">
                &copy; 2026 Roxaskii
            </Text>
        </Section>
    </Layout>
</template>